<!DOCTYPE html>
<html lang="en">
<head><style data-metaai-safe-area>:root { scroll-padding-top: var(--safe-area-scroll-padding-top, 0px); }
[data-safe-area-inset-root]::before {
  background: inherit;
  content: "";
  height: var(--safe-area-inset-top, 0px);
  inset: 0 0 auto;
  pointer-events: none;
  position: fixed;
  z-index: 2147483647;
}
</style><script data-metaai-safe-area-runtime>// (c) Meta Platforms, Inc. and affiliates. Confidential and proprietary.

(() => {
  const params = new URLSearchParams(window.location.search);
  const rawInset = params.get('top_inset_px');
  const parsedInset = rawInset !== null && /^\d+$/.test(rawInset)
    ? Number(rawInset)
    : 0;
  const topInset = params.get('has_top_banner') === '1'
    ? Math.min(parsedInset, 256)
    : 0;
  document.documentElement.style.setProperty('--safe-area-inset-top', `${topInset}px`);
  document.documentElement.style.setProperty('--safe-area-scroll-padding-top', `${topInset}px`);

  function observeNavigation() {
    const root = document.getElementById('root');
    if (root === null) return;
    const observed = new Set();
    let scheduled = false;

    function syncScrollPadding() {
      const elements = new Set(root.querySelectorAll('[data-safe-area-sticky-top]'));
      for (const element of observed) {
        if (!elements.has(element)) {
          resizeObserver.unobserve(element);
          observed.delete(element);
        }
      }
      for (const element of elements) {
        if (!observed.has(element)) {
          resizeObserver.observe(element);
          observed.add(element);
        }
      }
      let padding = topInset;
      for (const element of elements) {
        const style = window.getComputedStyle(element);
        if (style.position !== 'sticky' && style.position !== 'fixed') continue;
        const top = Number.parseFloat(style.top);
        if (Number.isFinite(top)) {
          padding = Math.max(padding, top + element.getBoundingClientRect().height);
        }
      }
      document.documentElement.style.setProperty(
        '--safe-area-scroll-padding-top', `${Math.ceil(padding)}px`,
      );
    }

    function scheduleUpdate() {
      if (scheduled) return;
      scheduled = true;
      queueMicrotask(() => {
        scheduled = false;
        syncScrollPadding();
      });
    }

    const resizeObserver = new ResizeObserver(scheduleUpdate);
    const mutationObserver = new MutationObserver(scheduleUpdate);
    mutationObserver.observe(root, {
      attributeFilter: ['class', 'data-safe-area-sticky-top', 'hidden', 'style'],
      attributes: true,
      childList: true,
      subtree: true,
    });
    window.addEventListener('resize', scheduleUpdate);
    scheduleUpdate();
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', observeNavigation, {once: true});
  } else {
    observeNavigation();
  }
})();
</script><script data-metaai-records-guard>// (c) Meta Platforms, Inc. and affiliates. Confidential and proprietary.

// When the records API rejects a write because the app is at its record
// limit, this page answers the next writes itself with the same rejection.
// The answers come after a delay, under an exponential backoff, and one probe
// write goes to the network per backoff window. A new record that the API
// accepts, or a delete that removes a record, ends the backoff. The backoff
// also ends when a write comes 60 s or more after the last window, and no probe
// from the last 60 s is in flight. The state is in memory only.
//
// The compiled-HTML contract checks (`stateful_crud_contract.rs` and
// `stateful_hosted_release.rs`) read this file as part of the app. So it must
// not contain a quoted records action, a browser storage API, the JSON request
// header or encoder, a quoted POST method, a collection argument, or a name
// bound to a quoted word. It must also not call a network function with a
// quoted URL.
(() => {
  const nativeFetch = window.fetch;
  if (typeof nativeFetch !== 'function') return;
  const NativeRequest = window.Request;
  const NativeResponse = window.Response;
  const NativeURL = window.URL;
  const NativePromise = window.Promise;
  const parseJson = JSON.parse;
  const reflectApply = Reflect.apply;
  const startTimer = window.setTimeout.bind(window);
  const stopTimer = window.clearTimeout.bind(window);
  const monotonicNow = window.performance.now.bind(window.performance);

  const CAPACITY_STATUS = 409;
  const CAPACITY_BODY = '{"error":"artifact record limit reached"}';
  const FIRST_WINDOW_MS = 1000;
  const MAX_WINDOW_MS = 60000;
  const LOCAL_ANSWER_DELAY_MS = 500;
  const MAX_TRACKED_RECORDS = 2048;
  const actionName = operation => ['records', operation].join('.');
  const CREATE = actionName('create');
  const PUT = actionName('put');
  const GET = actionName('get');
  const LIST = actionName('list');
  const DELETE = actionName('delete');
  const OBSERVED_ACTIONS = [CREATE, PUT, GET, LIST, DELETE];
  const POST_METHOD = ['PO', 'ST'].join('');
  const LOCAL_HEADERS = [
    [['content', 'type'].join('-'), ['application', 'json'].join('/') + '; charset=utf-8'],
    ['cache-control', 'no-store'],
    ['x-metaai-records-guard', 'capacity'],
  ];

  // `epoch` changes when a window opens or closes. A rejected or accepted write
  // that was sent in an earlier epoch does not change the window, so the writes
  // that were in flight when the limit was reached count as one rejection.
  let streak = 0;
  let windowEndsAt = 0;
  let epoch = 0;
  let activeProbe = null;
  const knownIds = new Set();
  const knownKeys = new Map();

  function recordKey(collection, value) {
    return `${collection}\n${value}`;
  }

  function rememberId(collection, id) {
    if (typeof id !== 'string') return;
    const key = recordKey(collection, id);
    knownIds.delete(key);
    knownIds.add(key);
    if (knownIds.size > MAX_TRACKED_RECORDS) knownIds.delete(knownIds.values().next().value);
  }

  // `savedId` is null when the outcome of the write is unknown. Then the key
  // keeps the id that an earlier answer saved.
  function rememberIdempotencyKey(collection, idempotencyKey, savedId) {
    if (typeof idempotencyKey !== 'string') return;
    const key = recordKey(collection, idempotencyKey);
    const id = savedId ?? knownKeys.get(key) ?? null;
    knownKeys.delete(key);
    knownKeys.set(key, id);
    if (knownKeys.size > MAX_TRACKED_RECORDS) knownKeys.delete(knownKeys.keys().next().value);
  }

  function forgetRecord(savedId) {
    knownIds.delete(savedId);
    for (const [idempotencyKey, keySavedId] of knownKeys) {
      if (keySavedId === savedId) knownKeys.delete(idempotencyKey);
    }
  }

  function forgetId(collection, id) {
    if (typeof id === 'string') forgetRecord(recordKey(collection, id));
  }

  function targetsActions(input, init) {
    const isRequest = input instanceof NativeRequest;
    const method = init?.method ?? (isRequest ? input.method : 'GET');
    if (String(method).toUpperCase() !== POST_METHOD) return false;
    const base = window.location.href;
    const url = isRequest ? input.url : String(input);
    return new NativeURL(url, base).href === new NativeURL('actions', base).href;
  }

  // Returns the body text, a promise of it for a Request body, or null when
  // the body cannot be JSON text.
  function requestBody(input, init) {
    const body = init?.body;
    if (body !== undefined && body !== null) return typeof body === 'string' ? body : null;
    return input instanceof NativeRequest ? input.clone().text() : null;
  }

  function requestSignal(input, init) {
    if (init !== undefined && init !== null && init.signal !== undefined) return init.signal;
    return input instanceof NativeRequest ? input.signal : null;
  }

  function parseAction(text) {
    let payload;
    try {
      payload = parseJson(text);
    } catch {
      return null;
    }
    if (payload === null || typeof payload !== 'object' || Array.isArray(payload)) return null;
    const name = payload.action;
    if (!OBSERVED_ACTIONS.includes(name)) return null;
    const args = payload.args ?? {};
    if (typeof args !== 'object' || Array.isArray(args)) return null;
    const collection = args.collection ?? 'items';
    if (typeof collection !== 'string') return null;
    return {name, args, collection};
  }

  function isWrite(action) {
    return action.name === CREATE || action.name === PUT;
  }

  // The records API accepts these writes at the limit when their record
  // exists: a create that replays a known idempotency key, and a put to a known
  // record. A key or id is known when this page saw its record saved, or sent
  // it in a write whose outcome is unknown.
  function mayStillSucceed(action) {
    if (action.name === CREATE) {
      const idempotencyKey = action.args.idempotency_key;
      return typeof idempotencyKey === 'string'
        && knownKeys.has(recordKey(action.collection, idempotencyKey));
    }
    const id = action.args.id;
    return typeof id === 'string' && knownIds.has(recordKey(action.collection, id));
  }

  function rememberUnknownOutcome(action) {
    if (action.name === CREATE) {
      rememberIdempotencyKey(action.collection, action.args.idempotency_key, null);
    } else {
      rememberId(action.collection, action.args.id);
    }
  }

  // The API rejects a known key or id for capacity only when its record does
  // not exist.
  function revokeExemption(action) {
    if (action.name === PUT) {
      forgetId(action.collection, action.args.id);
      return;
    }
    const key = recordKey(action.collection, action.args.idempotency_key);
    const savedId = knownKeys.get(key);
    knownKeys.delete(key);
    if (typeof savedId === 'string') forgetRecord(savedId);
  }

  // A probe that never settles stops holding writes back after the longest
  // window.
  function windowIsOpen(time) {
    if (time < windowEndsAt) return true;
    return activeProbe !== null && time - activeProbe.startedAt < MAX_WINDOW_MS;
  }

  function openWindow(sentEpoch) {
    if (sentEpoch !== epoch) return;
    streak += 1;
    windowEndsAt = monotonicNow() + Math.min(MAX_WINDOW_MS, FIRST_WINDOW_MS * 2 ** (streak - 1));
    epoch += 1;
  }

  function closeWindow() {
    if (streak === 0) return;
    streak = 0;
    windowEndsAt = 0;
    activeProbe = null;
    epoch += 1;
  }

  // The delay keeps an awaited retry loop from running on every microtask.
  function answerLocally(signal) {
    return new NativePromise((resolve, reject) => {
      if (signal?.aborted) {
        reject(signal.reason);
        return;
      }
      let timer = 0;
      const abort = () => {
        stopTimer(timer);
        reject(signal.reason);
      };
      timer = startTimer(() => {
        signal?.removeEventListener('abort', abort);
        resolve(new NativeResponse(CAPACITY_BODY, {status: CAPACITY_STATUS, headers: LOCAL_HEADERS}));
      }, LOCAL_ANSWER_DELAY_MS);
      signal?.addEventListener('abort', abort, {once: true});
    });
  }

  function responseData(text) {
    try {
      const payload = parseJson(text);
      return payload !== null && typeof payload === 'object' ? payload.data : undefined;
    } catch {
      return undefined;
    }
  }

  function track(action, data) {
    const collection = action.collection;
    switch (action.name) {
      case LIST:
        if (Array.isArray(data?.records)) {
          for (const record of data.records) rememberId(collection, record?.id);
        }
        return;
      case DELETE:
        if (data === true) {
          forgetId(collection, action.args.id);
          closeWindow();
        }
        return;
      case CREATE:
        if (typeof data?.id === 'string') {
          rememberIdempotencyKey(collection, action.args.idempotency_key, recordKey(collection, data.id));
        }
        rememberId(collection, data?.id);
        return;
      default:
        rememberId(collection, data?.id);
    }
  }

  async function observe(action, response, sent) {
    try {
      const status = response.status;
      const succeeded = status >= 200 && status < 300;
      // A write that the API accepts only below the limit proves free space.
      if (succeeded && isWrite(action) && !sent.mayStillSucceed && sent.epoch === epoch) {
        closeWindow();
      }
      const capacityCandidate = status === CAPACITY_STATUS && isWrite(action);
      if (!succeeded && !capacityCandidate) return;
      const text = await response.clone().text();
      if (succeeded) {
        track(action, responseData(text));
      } else if (text === CAPACITY_BODY) {
        if (sent.mayStillSucceed) revokeExemption(action);
        openWindow(sent.epoch);
      }
    } finally {
      if (sent.probe !== null && activeProbe === sent.probe) activeProbe = null;
    }
  }

  function handle(action, send, signal) {
    if (action === null) return send();
    const sent = {epoch, mayStillSucceed: false, probe: null};
    if (isWrite(action)) {
      sent.mayStillSucceed = mayStillSucceed(action);
      if (streak > 0 && !sent.mayStillSucceed) {
        const time = monotonicNow();
        if (windowIsOpen(time)) return answerLocally(signal);
        if (time - windowEndsAt < MAX_WINDOW_MS) {
          activeProbe = {startedAt: time};
          sent.probe = activeProbe;
        } else {
          // Another client or the agent can free space where this page cannot
          // see it. So after a quiet period the write goes out as a normal write.
          closeWindow();
          sent.epoch = epoch;
        }
      }
    }
    return send().then(
      response => observe(action, response, sent).then(() => response, () => response),
      error => {
        if (sent.probe !== null && activeProbe === sent.probe) activeProbe = null;
        // A write that fails or is aborted after it is sent can still save its
        // record.
        if (isWrite(action)) rememberUnknownOutcome(action);
        throw error;
      },
    );
  }

  function guardedFetch(input, init) {
    const self = this;
    const args = arguments;
    const send = () => reflectApply(nativeFetch, self, args);
    let body;
    let signal;
    try {
      if (!targetsActions(input, init)) return send();
      body = requestBody(input, init);
      signal = requestSignal(input, init);
    } catch {
      return send();
    }
    if (body === null) return send();
    if (typeof body === 'string') return handle(parseAction(body), send, signal);
    return body.then(text => handle(parseAction(text), send, signal), () => send());
  }

  try {
    window.fetch = guardedFetch;
  } catch {
    // A page that made the network function read-only keeps its own function.
  }
})();
</script><script data-metaai-app-links>(()=>{var at=Object.defineProperty;var r=(t,n)=>at(t,"name",{value:n,configurable:!0});(()=>{const t=window.open,n=window.fetch,o=HTMLAnchorElement.prototype.click,i=window.Worker,l=window.AbortController,a=URL.createObjectURL.bind(URL),c=Event.prototype.preventDefault,f=Event.prototype.stopPropagation,p=Event.prototype.stopImmediatePropagation,P=Object.getOwnPropertyDescriptor(Event.prototype,"defaultPrevented").get,k=Object.getOwnPropertyDescriptor(Event.prototype,"cancelBubble"),u="/__metaai/blobs/",C="/assets/_metaai/pdfjs-5.4.296/",M=100,L=16777216,y=32*1024*1024,h=4e3,g=new WeakMap,A=new WeakSet,d=[];let s=null,x=null,w=null,m=null,b=null;function v(t){if(typeof t!="string"||t.trim()==="")return null;let e;try{e=new URL(t,document.baseURI)}catch{return null}return(e.protocol==="http:"||e.protocol==="https:")&&e.origin===window.location.origin?e:null}r(v,"sameAppUrl");function $(t){const e=t.trim(),n=e.toLowerCase();return n===""||n==="_self"||n==="_parent"||n==="_top"?!1:![...document.getElementsByName(e)].some(t=>/^(IFRAME|OBJECT|EMBED)$/.test(t.tagName))}r($,"opensNewContext");function H(t){return/^\/(__metaai|api|assets)\//.test(t.pathname)}r(H,"isFileRoute");function I(t){const e=new URL(window.location.href);return t.hash!==""&&!/^#!?\//.test(t.hash)&&t.pathname===e.pathname&&t.search===e.search}r(I,"samePage");function N(t){return(t.querySelector("img[alt]")?.getAttribute("alt")||t.getAttribute("aria-label")||t.textContent||"").trim().slice(0,200)}r(N,"labelFor");function E(t,e){const n=document.createElement(t);return n.style.cssText=e,n}r(E,"styled");function B(t){const e=Uint8Array.from(atob(t.replace(/-/g,"+").replace(/_/g,"/")),t=>t.charCodeAt(0));return new TextDecoder("utf-8",{fatal:!0}).decode(e)}r(B,"textOf");function W(t){let e={disposition:t.searchParams.get("disposition")};try{const n=t.searchParams.get("token");n&&t.pathname.startsWith(u)&&(e=JSON.parse(B(n.split(".")[0]))||e)}catch{}return e.disposition==="attachment"}r(W,"isAttachment");function _(){try{const t=document.querySelectorAll(":modal");return t[t.length-1]||document.body}catch{return document.body}}r(_,"layerHost");function z(t,e){m===null&&(m=E("div","position:fixed;width:1px;height:1px;margin:-1px;padding:0;border:0;overflow:hidden;clip-path:inset(50%);white-space:nowrap;"),m.setAttribute("role","status"),m.setAttribute("data-metaai-link-status","")),m.parentNode!==e&&e.append(m);const n=m;n.textContent="",window.setTimeout(()=>{n.textContent=t},100)}r(z,"announce");function V(){x?.remove();const t=_();w?.isConnected||(w=document.createElement("style"),w.textContent="[data-metaai-link-note]::backdrop{display:none!important;background:none!important;backdrop-filter:none!important}",(document.head||document.documentElement).append(w));const e="This app cannot open its pages in a new tab.",n=E("div","position:fixed;inset:auto 16px calc(var(--safe-area-inset-bottom, 0px) + 24px);z-index:2147483647;box-sizing:border-box;width:auto;height:auto;max-width:360px;margin:0 auto;padding:12px 16px;border:0;border-radius:10px;background:rgba(17,17,17,0.92);color:#fff;font:400 14px/1.4 system-ui,sans-serif;text-align:center;overflow:visible;pointer-events:none;");n.setAttribute("data-metaai-link-note",""),n.setAttribute("aria-hidden","true"),n.textContent=e;const o=typeof n.showPopover=="function";o&&n.setAttribute("popover","manual"),t.append(n),o&&n.showPopover(),x=n,z(e,t),window.setTimeout(()=>{n.remove(),x===n&&(x=null)},h)}r(V,"showNote");function q(t){for(const e of t)if(!(!(e instanceof Element)||e===document.body||!e.isConnected||typeof e.focus!="function")&&(e.focus({preventScroll:!0}),document.activeElement===e))return}r(q,"focusBack");function R(){if(s===null)return;const{root:t,opener:e,before:n,release:o}=s;s=null,t.open&&t.close(),t.remove();try{o?.()}catch{}q([e,n,...d.slice().reverse()])}r(R,"closeViewer");function T(t){const e=E("p","margin:0;font:400 15px/1.4 system-ui,sans-serif;text-align:center;");return e.textContent=t,e}r(T,"viewerMessage");function U(t){const e=Math.min(t.length-4,1024);for(let n=0;n<e;n++)if(t[n]===37&&t[n+1]===80&&t[n+2]===68&&t[n+3]===70&&t[n+4]===45)return!0;return!1}r(U,"isPdf");function j(t,e){const n=new Uint8Array(e);let o=0;for(const e of t)n.set(e,o),o+=e.length;return n}r(j,"joined");async function K(t){if(!t.body){const e=new Uint8Array(await t.arrayBuffer());if(e.length>y)throw new Error("The file is too large to show.");return U(e)?e:null}const e=t.body.getReader(),n=[];let o=0,i=!1;for(;;){const{done:t,value:l}=await e.read();if(t)break;if(n.push(l),o+=l.length,o>y)throw e.cancel().catch(()=>{}),new Error("The file is too large to show.");if(!i&&o>=1028){if(!U(j(n,o)))return e.cancel().catch(()=>{}),null;i=!0}}const l=j(n,o);return i||U(l)?l:null}r(K,"pdfBytes");function J(){if(b===null){const t=new URL(C,window.location.href).href;b=Promise.all([import(`${t}pdf.min.mjs`),Reflect.apply(n,window,[`${t}pdf.worker.min.mjs`]).then(t=>{if(!t.ok)throw new Error("The pdf.js worker is missing.");return t.blob()})]).then(([e,n])=>({pdfjs:e,base:t,workerUrl:a(new Blob([n],{type:"text/javascript"}))})),b.catch(()=>{b=null})}return b}r(J,"loadPdfLibrary");async function Y(t,o,a,c){if(s?.root!==o)return;const f=new l;s.release=()=>f.abort();const p=await Reflect.apply(n,window,[t,{signal:f.signal}]);if(!p.ok)throw new Error("The file is not available.");const P=await K(p);if(P===null)throw new Error("The file is not a PDF.");const{pdfjs:k,base:u,workerUrl:C}=await J();if(s?.root!==o)return;const y=new i(C,{type:"module"}),h=new k.PDFWorker({port:y}),g=k.getDocument({data:P,worker:h,isEvalSupported:!1,wasmUrl:`${u}wasm/`});let A=null;s.release=()=>{A?.disconnect(),g.destroy().finally(()=>{h.destroy(),y.terminate()})};const d=await g.promise;if(s?.root!==o)return;let x={width:612,height:792};try{x=(await d.getPage(1)).getViewport({scale:1})}catch{}if(s?.root!==o)return;const w=E("div","flex:1 1 auto;min-height:0;box-sizing:border-box;width:100%;max-width:820px;overflow:auto;overscroll-behavior:contain;-webkit-overflow-scrolling:touch;");w.tabIndex=0,w.setAttribute("role","region"),w.setAttribute("aria-label",c||"PDF");const m=new Map,b=Math.min(d.numPages,M);for(let t=1;t<=b;t++){const e=E("canvas",`display:block;box-sizing:border-box;width:100%;aspect-ratio:${x.width} / ${x.height};margin:0 0 12px;background:#fff;border-radius:2px;`);e.setAttribute("role","img"),e.setAttribute("aria-label",`Page ${t} of ${d.numPages}`),m.set(e,{number:t,busy:!1,drawing:null,drawn:!1,failed:!1,near:!1}),w.append(e)}d.numPages>b&&w.append(T(`This viewer shows the first ${b} of ${d.numPages} pages.`));const v=r(async(t,e)=>{if(!(e.busy||e.drawn||e.failed)){e.busy=!0;try{const n=await d.getPage(e.number);if(!e.near)return;const o=n.getViewport({scale:1});t.style.aspectRatio=`${o.width} / ${o.height}`;const i=Math.sqrt(L/(o.width*o.height)),l=Math.min(t.clientWidth*Math.min(window.devicePixelRatio||1,3)/o.width,i),a=n.getViewport({scale:l});t.width=Math.floor(a.width),t.height=Math.floor(a.height),e.drawing=n.render({canvasContext:t.getContext("2d"),viewport:a}),await e.drawing.promise,e.drawn=!0}catch(n){n?.name!=="RenderingCancelledException"&&(e.failed=!0,A?.unobserve(t),t.replaceWith(T(`Page ${e.number} cannot be shown.`)))}finally{e.drawing=null,e.busy=!1}e.near&&!e.drawn&&await v(t,e)}},"draw");A=new IntersectionObserver(t=>{for(const e of t){const t=m.get(e.target);t.near=e.isIntersecting,e.isIntersecting?v(e.target,t).catch(()=>{}):(t.drawn||t.busy)&&(t.drawing?.cancel(),t.drawn=!1,e.target.width=0,e.target.height=0)}},{root:w,rootMargin:"200% 0px"}),a.replaceWith(w);for(const t of m.keys())A.observe(t)}r(Y,"showPdf");function D(t,e,n){const o=document.activeElement;R();const i=typeof HTMLDialogElement=="function"&&typeof HTMLDialogElement.prototype.showModal=="function",l="var(--safe-area-inset-top, 0px)",a=E(i?"dialog":"div",`position:fixed;inset:0;z-index:2147483647;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:16px;box-sizing:border-box;width:100%;height:100%;max-width:none;max-height:none;margin:0;border:0;padding:calc(${l} + 68px) 16px 24px;background:rgba(0,0,0,0.88);color:#fff;overflow:hidden;overscroll-behavior:contain;pointer-events:auto;`);a.setAttribute("data-metaai-file-viewer",""),a.setAttribute("aria-label",e||"File"),i||(a.setAttribute("role","dialog"),a.setAttribute("aria-modal","true"));const f=E("button",`position:absolute;top:calc(${l} + 12px);right:12px;width:44px;height:44px;padding:0;border:0;border-radius:22px;background:rgba(255,255,255,0.18);color:#fff;font:400 28px/44px system-ui,sans-serif;cursor:pointer;pointer-events:auto;`);f.type="button",f.textContent="\xD7",f.setAttribute("aria-label","Close"),f.setAttribute("data-metaai-file-viewer-close","");const p=E("img","display:block;flex:0 1 auto;min-height:0;max-width:100%;max-height:100%;object-fit:contain;border-radius:4px;");p.alt=e,p.addEventListener("error",()=>{const n=T("Loading\u2026");p.replaceWith(n),Y(t,a,n,e).catch(()=>{n.isConnected&&n.replaceWith(T("This file cannot be shown here."))})},{once:!0}),p.src=t,a.append(f,p),a.addEventListener("cancel",t=>{Reflect.apply(c,t,[]),s?.root===a&&R()}),a.addEventListener("close",()=>{s?.root===a&&R()}),s={root:a,opener:n,before:o,release:null},document.body.append(a),i&&a.showModal(),f.focus({preventScroll:!0})}r(D,"showViewer");function G(t,e,o){const i=new AbortController;Reflect.apply(n,window,[t.href,{signal:i.signal}]).then(n=>{i.abort(),n.ok?window.location.assign(t.href):D(t.href,e,o)},()=>D(t.href,e,o))}r(G,"download");function S(t,e,n){H(t)?W(t)?G(t,e,n):D(t.href,e,n):I(t)?window.location.hash=t.hash:V()}r(S,"openOutside");function Q(n,o){let i=null,l=0,a=n.href;const c=r(e=>{try{const n=v(String(e));if(n===null){i!==null&&s===i&&R(),i=null,l=0,Reflect.apply(t,window,[String(e)]);return}const c=s;S(n,"",o),i=s!==c?s:null,l=i===null?Date.now()+h:0,a=n.href}catch{}},"go"),f={get href(){return a},set href(t){c(t)},assign:c,replace:c,reload(){},toString:r(()=>a,"toString")};return c(n.href),{opener:null,get closed(){return i!==null?s!==i:Date.now()>=l},get location(){return f},set location(t){c(t)},focus(){},blur(){},close(){i!==null&&s===i&&R(),i=null,l=0},postMessage(){},addEventListener(){},removeEventListener(){}}}r(Q,"standIn");function X(t){if(s===null)return!1;const e=t.relatedTarget;return t.composedPath().includes(s.root)||e instanceof Node&&s.root.contains(e)}r(X,"insideViewer");function Z(t){const e=[...s.root.querySelectorAll('button, a[href], [tabindex="0"]')],n=e.indexOf(document.activeElement);(t.shiftKey?e[n<=0?e.length-1:n-1]:e[n<0||n===e.length-1?0:n+1])?.focus()}r(Z,"moveFocus");function tt(t){try{if(s!==null&&!s.root.isConnected&&(s=null),s===null){t.type==="focusin"&&t.target instanceof Element&&d[d.length-1]!==t.target&&(d.push(t.target),d.length>5&&d.shift());return}if(t.type==="keydown"&&(t.key==="Escape"||t.key==="Tab")){Reflect.apply(c,t,[]),Reflect.apply(p,t,[]),t.key==="Escape"?R():Z(t);return}if(!X(t)||(Reflect.apply(p,t,[]),t.type!=="click"))return;if(t.detail>1){Reflect.apply(c,t,[]);return}const e=t.target;(e===s.root||e instanceof Element&&e.closest("[data-metaai-file-viewer-close]"))&&R()}catch{}}r(tt,"shield");function et(t,e){return t instanceof HTMLInputElement?/^(checkbox|radio|file|color)$/.test(t.type)||/^(submit|reset|image)$/.test(t.type)&&t.form!==null:t instanceof HTMLButtonElement?t.type!=="button"&&t.form!==null:t instanceof HTMLLabelElement?t.control!==null&&!t.control.contains(e):t instanceof HTMLMediaElement?t.controls:t instanceof HTMLElement&&t.tagName==="SUMMARY"&&t.parentElement?.tagName==="DETAILS"}r(et,"ownClickAction");function nt(t){for(const e of t){if(e instanceof Element&&e.matches("a[href], area[href]"))return e;if(et(e,t[0]))return null}return null}r(nt,"anchorFor");function ot(t){const e=g.get(t);if(!(e===void 0||e.held)){g.delete(t);try{if(e.host.removeEventListener(t.type,e.last),Reflect.apply(P,t,[]))return;e.done=!0,Reflect.apply(c,t,[]),S(e.url,e.label,e.opener)}catch{}}}r(ot,"decide");function rt(t){const e=g.get(t);if(e!==void 0){g.delete(t);try{e.host.removeEventListener(t.type,e.last),e.held&&!e.appCancelled&&S(e.url,e.label,e.opener)}catch{}}}r(rt,"settle");function it(t,n){const o=[];for(const i of t)try{const t=i[n];if(typeof t!="function"||A.has(t))continue;const l=r(function(...e){const n=Reflect.apply(t,this,e),o=n===!1?g.get(e[0]):void 0;return o&&(o.appCancelled=!0),n},"wrapper");A.add(l),i[n]=l,o.push(()=>{i[n]===l&&(i[n]=t)})}catch{}return()=>o.forEach(t=>t())}r(it,"watchHandlers");function O(t,n,o,i,l,a){const u={url:n,label:o,opener:i,host:l,held:!1,done:!1,appCancelled:!1,last:null};u.last=e=>{e===t&&ot(t)},g.set(t,u),l.addEventListener(t.type,u.last);const C=it(a,`on${t.type}`),M=r(()=>{C(),rt(t)},"end");window.setTimeout(M,0);const L=r(()=>{u.held||u.done||g.get(t)!==u||(u.held=!0,Reflect.apply(P,t,[])?u.appCancelled=!0:Reflect.apply(c,t,[]))},"hold"),y=r(t=>u.held||u.done?u.appCancelled:Reflect.apply(P,t,[]),"appView"),h=r((e,n)=>Object.defineProperty(t,e,{configurable:!0,...n}),"define");return h("stopPropagation",{writable:!0,value(){return L(),Reflect.apply(f,this,arguments)}}),h("stopImmediatePropagation",{writable:!0,value(){return L(),Reflect.apply(p,this,arguments)}}),h("preventDefault",{writable:!0,value(){return u.appCancelled=!0,Reflect.apply(c,this,arguments)}}),h("defaultPrevented",{get(){return y(this)}}),h("returnValue",{get(){return!y(this)},set(t){t||(u.appCancelled=!0,Reflect.apply(c,this,[]))}}),k?.get&&k.set&&h("cancelBubble",{get(){return Reflect.apply(k.get,this,[])},set(t){t&&L(),Reflect.apply(k.set,this,[t])}}),M}r(O,"track");function F(t){try{if(!t.cancelable||t.button!==(t.type==="auxclick"?1:0))return;const e=t.composedPath(),n=nt(e);if(!n||n.hasAttribute("download")||n.isContentEditable||!t.bubbles&&e[0]!==n)return;const o=v(n.getAttribute("href"));if(o===null)return;(t.type==="auxclick"||t.ctrlKey||t.metaKey||t.shiftKey||$(n.getAttribute("target")||""))&&O(t,o,N(n),n,t.bubbles?window:n,e)}catch{}}r(F,"remember");try{for(const t of["pointerdown","pointerup","mousedown","mouseup","touchstart","touchend","click","auxclick","dblclick","focusin","focusout","keydown","keyup"])window.addEventListener(t,tt,!0);window.addEventListener("click",F,!0),window.addEventListener("auxclick",F,!0),window.open=r(function(n,o){try{const t=o==null?"":String(o);if(t.trim()===""||$(t)){const t=v(n==null?"":String(n));if(t!==null)return Q(t,document.activeElement)}}catch{}return Reflect.apply(t,this,arguments)},"open"),HTMLAnchorElement.prototype.click=r(function(){try{if(!this.isConnected&&!this.hasAttribute("download")){const t=v(this.getAttribute("href"));if(t!==null&&$(this.getAttribute("target")||"")){const e=new MouseEvent("click",{bubbles:!0,cancelable:!0,composed:!0,view:window}),n=[];for(let t=this;t!==null;t=t.parentNode)n.push(t);const o=O(e,t,N(this),document.activeElement,this.getRootNode(),n);this.dispatchEvent(e),o();return}}}catch{}return Reflect.apply(o,this,arguments)},"click")}catch{}})();})();
</script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>React Artifact</title>
  <script data-metaai-device-permissions="1">(function installDevicePermissionRuntime() {
  if (window.parent === window)
    return;
  let parentOrigin;
  try {
    const embeddingOrigin = window.location.ancestorOrigins?.[0] || document.referrer, { hostname, origin, port, protocol } = new URL(embeddingOrigin), supportedHost = hostname === "meta.ai" || hostname === "ecto1.ai" || [".meta.ai", ".ecto1.ai", ".internalfb.com", ".hatch.club"].some((suffix) => hostname.endsWith(suffix));
    if (hostname === "localhost" && (protocol === "http:" || protocol === "https:") || protocol === "https:" && port === "" && supportedHost)
      parentOrigin = origin;
  } catch {
    return;
  }
  if (!parentOrigin)
    return;
  function request(capability) {
    try {
      const policy = document.permissionsPolicy || document.featurePolicy;
      if (navigator.userActivation?.isActive === !0 && policy?.allowsFeature(capability) === !1)
        window.parent.postMessage({ type: "ecto:artifact-device-permission-request", version: 1, capability }, parentOrigin);
    } catch {}
  }
  function hasAudio(constraints) {
    for (let value = constraints;value != null; value = Object.getPrototypeOf(value)) {
      const descriptor = Object.getOwnPropertyDescriptor(value, "audio");
      if (descriptor)
        return Boolean(descriptor.value);
    }
    return !1;
  }
  function wrap(receiver, name, capability, enabled) {
    try {
      if ((document.permissionsPolicy || document.featurePolicy)?.allowsFeature(capability) !== !1)
        return;
      const native = receiver?.[name];
      if (typeof native !== "function")
        return;
      receiver[name] = function() {
        try {
          if (this === receiver && enabled(arguments))
            request(capability);
        } catch {}
        return Reflect.apply(native, this, arguments);
      };
    } catch {}
  }
  wrap(navigator.mediaDevices, "getUserMedia", "microphone", (args) => hasAudio(args[0]));
  const hasPositionCallback = (args) => typeof args[0] === "function";
  wrap(navigator.geolocation, "getCurrentPosition", "geolocation", hasPositionCallback);
  wrap(navigator.geolocation, "watchPosition", "geolocation", hasPositionCallback);
})();</script>
  <style>*, ::before, ::after {
  --tw-border-spacing-x: 0;
  --tw-border-spacing-y: 0;
  --tw-translate-x: 0;
  --tw-translate-y: 0;
  --tw-rotate: 0;
  --tw-skew-x: 0;
  --tw-skew-y: 0;
  --tw-scale-x: 1;
  --tw-scale-y: 1;
  --tw-pan-x:  ;
  --tw-pan-y:  ;
  --tw-pinch-zoom:  ;
  --tw-scroll-snap-strictness: proximity;
  --tw-gradient-from-position:  ;
  --tw-gradient-via-position:  ;
  --tw-gradient-to-position:  ;
  --tw-ordinal:  ;
  --tw-slashed-zero:  ;
  --tw-numeric-figure:  ;
  --tw-numeric-spacing:  ;
  --tw-numeric-fraction:  ;
  --tw-ring-inset:  ;
  --tw-ring-offset-width: 0px;
  --tw-ring-offset-color: #fff;
  --tw-ring-color: rgb(59 130 246 / 0.5);
  --tw-ring-offset-shadow: 0 0 #0000;
  --tw-ring-shadow: 0 0 #0000;
  --tw-shadow: 0 0 #0000;
  --tw-shadow-colored: 0 0 #0000;
  --tw-blur:  ;
  --tw-brightness:  ;
  --tw-contrast:  ;
  --tw-grayscale:  ;
  --tw-hue-rotate:  ;
  --tw-invert:  ;
  --tw-saturate:  ;
  --tw-sepia:  ;
  --tw-drop-shadow:  ;
  --tw-backdrop-blur:  ;
  --tw-backdrop-brightness:  ;
  --tw-backdrop-contrast:  ;
  --tw-backdrop-grayscale:  ;
  --tw-backdrop-hue-rotate:  ;
  --tw-backdrop-invert:  ;
  --tw-backdrop-opacity:  ;
  --tw-backdrop-saturate:  ;
  --tw-backdrop-sepia:  ;
  --tw-contain-size:  ;
  --tw-contain-layout:  ;
  --tw-contain-paint:  ;
  --tw-contain-style:  ;
}

::backdrop {
  --tw-border-spacing-x: 0;
  --tw-border-spacing-y: 0;
  --tw-translate-x: 0;
  --tw-translate-y: 0;
  --tw-rotate: 0;
  --tw-skew-x: 0;
  --tw-skew-y: 0;
  --tw-scale-x: 1;
  --tw-scale-y: 1;
  --tw-pan-x:  ;
  --tw-pan-y:  ;
  --tw-pinch-zoom:  ;
  --tw-scroll-snap-strictness: proximity;
  --tw-gradient-from-position:  ;
  --tw-gradient-via-position:  ;
  --tw-gradient-to-position:  ;
  --tw-ordinal:  ;
  --tw-slashed-zero:  ;
  --tw-numeric-figure:  ;
  --tw-numeric-spacing:  ;
  --tw-numeric-fraction:  ;
  --tw-ring-inset:  ;
  --tw-ring-offset-width: 0px;
  --tw-ring-offset-color: #fff;
  --tw-ring-color: rgb(59 130 246 / 0.5);
  --tw-ring-offset-shadow: 0 0 #0000;
  --tw-ring-shadow: 0 0 #0000;
  --tw-shadow: 0 0 #0000;
  --tw-shadow-colored: 0 0 #0000;
  --tw-blur:  ;
  --tw-brightness:  ;
  --tw-contrast:  ;
  --tw-grayscale:  ;
  --tw-hue-rotate:  ;
  --tw-invert:  ;
  --tw-saturate:  ;
  --tw-sepia:  ;
  --tw-drop-shadow:  ;
  --tw-backdrop-blur:  ;
  --tw-backdrop-brightness:  ;
  --tw-backdrop-contrast:  ;
  --tw-backdrop-grayscale:  ;
  --tw-backdrop-hue-rotate:  ;
  --tw-backdrop-invert:  ;
  --tw-backdrop-opacity:  ;
  --tw-backdrop-saturate:  ;
  --tw-backdrop-sepia:  ;
  --tw-contain-size:  ;
  --tw-contain-layout:  ;
  --tw-contain-paint:  ;
  --tw-contain-style:  ;
}

/*
! tailwindcss v3.4.18 | MIT License | https://tailwindcss.com
*/

/*
1. Prevent padding and border from affecting element width. (https://github.com/mozdevs/cssremedy/issues/4)
2. Allow adding a border to an element by just adding a border-width. (https://github.com/tailwindcss/tailwindcss/pull/116)
*/

*,
::before,
::after {
  box-sizing: border-box;
  /* 1 */
  border-width: 0;
  /* 2 */
  border-style: solid;
  /* 2 */
  border-color: #e5e7eb;
  /* 2 */
}

::before,
::after {
  --tw-content: '';
}

/*
1. Use a consistent sensible line-height in all browsers.
2. Prevent adjustments of font size after orientation changes in iOS.
3. Use a more readable tab size.
4. Use the user's configured `sans` font-family by default.
5. Use the user's configured `sans` font-feature-settings by default.
6. Use the user's configured `sans` font-variation-settings by default.
7. Disable tap highlights on iOS
*/

html,
:host {
  line-height: 1.5;
  /* 1 */
  -webkit-text-size-adjust: 100%;
  /* 2 */
  -moz-tab-size: 4;
  /* 3 */
  -o-tab-size: 4;
     tab-size: 4;
  /* 3 */
  font-family: ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";
  /* 4 */
  font-feature-settings: normal;
  /* 5 */
  font-variation-settings: normal;
  /* 6 */
  -webkit-tap-highlight-color: transparent;
  /* 7 */
}

/*
1. Remove the margin in all browsers.
2. Inherit line-height from `html` so users can set them as a class directly on the `html` element.
*/

body {
  margin: 0;
  /* 1 */
  line-height: inherit;
  /* 2 */
}

/*
1. Add the correct height in Firefox.
2. Correct the inheritance of border color in Firefox. (https://bugzilla.mozilla.org/show_bug.cgi?id=190655)
3. Ensure horizontal rules are visible by default.
*/

hr {
  height: 0;
  /* 1 */
  color: inherit;
  /* 2 */
  border-top-width: 1px;
  /* 3 */
}

/*
Add the correct text decoration in Chrome, Edge, and Safari.
*/

abbr:where([title]) {
  -webkit-text-decoration: underline dotted;
          text-decoration: underline dotted;
}

/*
Remove the default font size and weight for headings.
*/

h1,
h2,
h3,
h4,
h5,
h6 {
  font-size: inherit;
  font-weight: inherit;
}

/*
Reset links to optimize for opt-in styling instead of opt-out.
*/

a {
  color: inherit;
  text-decoration: inherit;
}

/*
Add the correct font weight in Edge and Safari.
*/

b,
strong {
  font-weight: bolder;
}

/*
1. Use the user's configured `mono` font-family by default.
2. Use the user's configured `mono` font-feature-settings by default.
3. Use the user's configured `mono` font-variation-settings by default.
4. Correct the odd `em` font sizing in all browsers.
*/

code,
kbd,
samp,
pre {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
  /* 1 */
  font-feature-settings: normal;
  /* 2 */
  font-variation-settings: normal;
  /* 3 */
  font-size: 1em;
  /* 4 */
}

/*
Add the correct font size in all browsers.
*/

small {
  font-size: 80%;
}

/*
Prevent `sub` and `sup` elements from affecting the line height in all browsers.
*/

sub,
sup {
  font-size: 75%;
  line-height: 0;
  position: relative;
  vertical-align: baseline;
}

sub {
  bottom: -0.25em;
}

sup {
  top: -0.5em;
}

/*
1. Remove text indentation from table contents in Chrome and Safari. (https://bugs.chromium.org/p/chromium/issues/detail?id=999088, https://bugs.webkit.org/show_bug.cgi?id=201297)
2. Correct table border color inheritance in all Chrome and Safari. (https://bugs.chromium.org/p/chromium/issues/detail?id=935729, https://bugs.webkit.org/show_bug.cgi?id=195016)
3. Remove gaps between table borders by default.
*/

table {
  text-indent: 0;
  /* 1 */
  border-color: inherit;
  /* 2 */
  border-collapse: collapse;
  /* 3 */
}

/*
1. Change the font styles in all browsers.
2. Remove the margin in Firefox and Safari.
3. Remove default padding in all browsers.
*/

button,
input,
optgroup,
select,
textarea {
  font-family: inherit;
  /* 1 */
  font-feature-settings: inherit;
  /* 1 */
  font-variation-settings: inherit;
  /* 1 */
  font-size: 100%;
  /* 1 */
  font-weight: inherit;
  /* 1 */
  line-height: inherit;
  /* 1 */
  letter-spacing: inherit;
  /* 1 */
  color: inherit;
  /* 1 */
  margin: 0;
  /* 2 */
  padding: 0;
  /* 3 */
}

/*
Remove the inheritance of text transform in Edge and Firefox.
*/

button,
select {
  text-transform: none;
}

/*
1. Correct the inability to style clickable types in iOS and Safari.
2. Remove default button styles.
*/

button,
input:where([type='button']),
input:where([type='reset']),
input:where([type='submit']) {
  -webkit-appearance: button;
  /* 1 */
  background-color: transparent;
  /* 2 */
  background-image: none;
  /* 2 */
}

/*
Use the modern Firefox focus style for all focusable elements.
*/

:-moz-focusring {
  outline: auto;
}

/*
Remove the additional `:invalid` styles in Firefox. (https://github.com/mozilla/gecko-dev/blob/2f9eacd9d3d995c937b4251a5557d95d494c9be1/layout/style/res/forms.css#L728-L737)
*/

:-moz-ui-invalid {
  box-shadow: none;
}

/*
Add the correct vertical alignment in Chrome and Firefox.
*/

progress {
  vertical-align: baseline;
}

/*
Correct the cursor style of increment and decrement buttons in Safari.
*/

::-webkit-inner-spin-button,
::-webkit-outer-spin-button {
  height: auto;
}

/*
1. Correct the odd appearance in Chrome and Safari.
2. Correct the outline style in Safari.
*/

[type='search'] {
  -webkit-appearance: textfield;
  /* 1 */
  outline-offset: -2px;
  /* 2 */
}

/*
Remove the inner padding in Chrome and Safari on macOS.
*/

::-webkit-search-decoration {
  -webkit-appearance: none;
}

/*
1. Correct the inability to style clickable types in iOS and Safari.
2. Change font properties to `inherit` in Safari.
*/

::-webkit-file-upload-button {
  -webkit-appearance: button;
  /* 1 */
  font: inherit;
  /* 2 */
}

/*
Add the correct display in Chrome and Safari.
*/

summary {
  display: list-item;
}

/*
Removes the default spacing and border for appropriate elements.
*/

blockquote,
dl,
dd,
h1,
h2,
h3,
h4,
h5,
h6,
hr,
figure,
p,
pre {
  margin: 0;
}

fieldset {
  margin: 0;
  padding: 0;
}

legend {
  padding: 0;
}

ol,
ul,
menu {
  list-style: none;
  margin: 0;
  padding: 0;
}

/*
Reset default styling for dialogs.
*/

dialog {
  padding: 0;
}

/*
Prevent resizing textareas horizontally by default.
*/

textarea {
  resize: vertical;
}

/*
1. Reset the default placeholder opacity in Firefox. (https://github.com/tailwindlabs/tailwindcss/issues/3300)
2. Set the default placeholder color to the user's configured gray 400 color.
*/

input::-moz-placeholder, textarea::-moz-placeholder {
  opacity: 1;
  /* 1 */
  color: #9ca3af;
  /* 2 */
}

input::placeholder,
textarea::placeholder {
  opacity: 1;
  /* 1 */
  color: #9ca3af;
  /* 2 */
}

/*
Set the default cursor for buttons.
*/

button,
[role="button"] {
  cursor: pointer;
}

/*
Make sure disabled buttons don't get the pointer cursor.
*/

:disabled {
  cursor: default;
}

/*
1. Make replaced elements `display: block` by default. (https://github.com/mozdevs/cssremedy/issues/14)
2. Add `vertical-align: middle` to align replaced elements more sensibly by default. (https://github.com/jensimmons/cssremedy/issues/14#issuecomment-634934210)
   This can trigger a poorly considered lint error in some tools but is included by design.
*/

img,
svg,
video,
canvas,
audio,
iframe,
embed,
object {
  display: block;
  /* 1 */
  vertical-align: middle;
  /* 2 */
}

/*
Constrain images and videos to the parent width and preserve their intrinsic aspect ratio. (https://github.com/mozdevs/cssremedy/issues/14)
*/

img,
video {
  max-width: 100%;
  height: auto;
}

/* Make elements with the HTML hidden attribute stay hidden by default */

[hidden]:where(:not([hidden="until-found"])) {
  display: none;
}

.pointer-events-none {
  pointer-events: none;
}

.fixed {
  position: fixed;
}

.absolute {
  position: absolute;
}

.relative {
  position: relative;
}

.sticky {
  position: sticky;
}

.inset-0 {
  inset: 0px;
}

.bottom-4 {
  bottom: 1rem;
}

.bottom-5 {
  bottom: 1.25rem;
}

.left-1\/2 {
  left: 50%;
}

.left-2\.5 {
  left: 0.625rem;
}

.left-4 {
  left: 1rem;
}

.left-5 {
  left: 1.25rem;
}

.right-5 {
  right: 1.25rem;
}

.top-1\/2 {
  top: 50%;
}

.top-5 {
  top: 1.25rem;
}

.z-\[10000\] {
  z-index: 10000;
}

.z-\[1000\] {
  z-index: 1000;
}

.z-\[1\] {
  z-index: 1;
}

.z-\[900\] {
  z-index: 900;
}

.z-\[999\] {
  z-index: 999;
}

.mx-auto {
  margin-left: auto;
  margin-right: auto;
}

.my-3 {
  margin-top: 0.75rem;
  margin-bottom: 0.75rem;
}

.mb-1 {
  margin-bottom: 0.25rem;
}

.mb-2 {
  margin-bottom: 0.5rem;
}

.mb-3 {
  margin-bottom: 0.75rem;
}

.mb-4 {
  margin-bottom: 1rem;
}

.mb-8 {
  margin-bottom: 2rem;
}

.ml-2 {
  margin-left: 0.5rem;
}

.ml-auto {
  margin-left: auto;
}

.mt-1 {
  margin-top: 0.25rem;
}

.mt-16 {
  margin-top: 4rem;
}

.mt-2 {
  margin-top: 0.5rem;
}

.mt-3 {
  margin-top: 0.75rem;
}

.mt-4 {
  margin-top: 1rem;
}

.mt-5 {
  margin-top: 1.25rem;
}

.mt-6 {
  margin-top: 1.5rem;
}

.mt-8 {
  margin-top: 2rem;
}

.mt-auto {
  margin-top: auto;
}

.block {
  display: block;
}

.inline-block {
  display: inline-block;
}

.flex {
  display: flex;
}

.inline-flex {
  display: inline-flex;
}

.grid {
  display: grid;
}

.hidden {
  display: none;
}

.h-1\.5 {
  height: 0.375rem;
}

.h-10 {
  height: 2.5rem;
}

.h-11 {
  height: 2.75rem;
}

.h-12 {
  height: 3rem;
}

.h-14 {
  height: 3.5rem;
}

.h-2 {
  height: 0.5rem;
}

.h-3\.5 {
  height: 0.875rem;
}

.h-4 {
  height: 1rem;
}

.h-5 {
  height: 1.25rem;
}

.h-6 {
  height: 1.5rem;
}

.h-7 {
  height: 1.75rem;
}

.h-8 {
  height: 2rem;
}

.h-\[2\.5px\] {
  height: 2.5px;
}

.h-\[42px\] {
  height: 42px;
}

.min-h-\[100px\] {
  min-height: 100px;
}

.min-h-\[220px\] {
  min-height: 220px;
}

.min-h-\[280px\] {
  min-height: 280px;
}

.min-h-\[560px\] {
  min-height: 560px;
}

.min-h-full {
  min-height: 100%;
}

.w-1\.5 {
  width: 0.375rem;
}

.w-10 {
  width: 2.5rem;
}

.w-11 {
  width: 2.75rem;
}

.w-12 {
  width: 3rem;
}

.w-14 {
  width: 3.5rem;
}

.w-2 {
  width: 0.5rem;
}

.w-3\.5 {
  width: 0.875rem;
}

.w-4 {
  width: 1rem;
}

.w-5 {
  width: 1.25rem;
}

.w-6 {
  width: 1.5rem;
}

.w-7 {
  width: 1.75rem;
}

.w-8 {
  width: 2rem;
}

.w-\[300px\] {
  width: 300px;
}

.w-\[42px\] {
  width: 42px;
}

.w-fit {
  width: -moz-fit-content;
  width: fit-content;
}

.w-full {
  width: 100%;
}

.min-w-0 {
  min-width: 0px;
}

.min-w-\[140px\] {
  min-width: 140px;
}

.min-w-\[200px\] {
  min-width: 200px;
}

.max-w-\[1200px\] {
  max-width: 1200px;
}

.max-w-\[1280px\] {
  max-width: 1280px;
}

.max-w-\[320px\] {
  max-width: 320px;
}

.max-w-\[720px\] {
  max-width: 720px;
}

.max-w-\[85vw\] {
  max-width: 85vw;
}

.flex-1 {
  flex: 1 1 0%;
}

.shrink-0 {
  flex-shrink: 0;
}

.-translate-x-1\/2 {
  --tw-translate-x: -50%;
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

.-translate-y-1\/2 {
  --tw-translate-y: -50%;
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

.rotate-180 {
  --tw-rotate: 180deg;
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

.scale-\[1\.4\] {
  --tw-scale-x: 1.4;
  --tw-scale-y: 1.4;
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

.resize-y {
  resize: vertical;
}

.resize {
  resize: both;
}

.scroll-mt-28 {
  scroll-margin-top: 7rem;
}

.grid-cols-3 {
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.flex-col {
  flex-direction: column;
}

.flex-wrap {
  flex-wrap: wrap;
}

.items-start {
  align-items: flex-start;
}

.items-end {
  align-items: flex-end;
}

.items-center {
  align-items: center;
}

.justify-end {
  justify-content: flex-end;
}

.justify-center {
  justify-content: center;
}

.justify-between {
  justify-content: space-between;
}

.gap-1 {
  gap: 0.25rem;
}

.gap-1\.5 {
  gap: 0.375rem;
}

.gap-2 {
  gap: 0.5rem;
}

.gap-3 {
  gap: 0.75rem;
}

.gap-4 {
  gap: 1rem;
}

.gap-5 {
  gap: 1.25rem;
}

.gap-6 {
  gap: 1.5rem;
}

.gap-8 {
  gap: 2rem;
}

.gap-\[5px\] {
  gap: 5px;
}

.gap-x-6 {
  -moz-column-gap: 1.5rem;
       column-gap: 1.5rem;
}

.gap-y-2 {
  row-gap: 0.5rem;
}

.space-y-2\.5 > :not([hidden]) ~ :not([hidden]) {
  --tw-space-y-reverse: 0;
  margin-top: calc(0.625rem * calc(1 - var(--tw-space-y-reverse)));
  margin-bottom: calc(0.625rem * var(--tw-space-y-reverse));
}

.overflow-hidden {
  overflow: hidden;
}

.overflow-y-auto {
  overflow-y: auto;
}

.whitespace-nowrap {
  white-space: nowrap;
}

.rounded {
  border-radius: 0.25rem;
}

.rounded-2xl {
  border-radius: 1rem;
}

.rounded-\[10px\] {
  border-radius: 10px;
}

.rounded-\[14px\] {
  border-radius: 14px;
}

.rounded-full {
  border-radius: 9999px;
}

.rounded-lg {
  border-radius: 0.5rem;
}

.rounded-md {
  border-radius: 0.375rem;
}

.rounded-xl {
  border-radius: 0.75rem;
}

.border {
  border-width: 1px;
}

.border-2 {
  border-width: 2px;
}

.border-b {
  border-bottom-width: 1px;
}

.border-l {
  border-left-width: 1px;
}

.border-t {
  border-top-width: 1px;
}

.border-\[rgba\(240\2c 136\2c 62\2c \.1\)\] {
  border-color: rgba(240,136,62,.1);
}

.border-\[rgba\(63\2c 185\2c 80\2c \.08\)\] {
  border-color: rgba(63,185,80,.08);
}

.border-\[rgba\(88\2c 166\2c 255\2c \.04\)\] {
  border-color: rgba(88,166,255,.04);
}

.border-\[rgba\(88\2c 166\2c 255\2c \.06\)\] {
  border-color: rgba(88,166,255,.06);
}

.border-\[rgba\(88\2c 166\2c 255\2c \.08\)\] {
  border-color: rgba(88,166,255,.08);
}

.border-\[rgba\(88\2c 166\2c 255\2c \.1\)\] {
  border-color: rgba(88,166,255,.1);
}

.border-\[rgba\(88\2c 166\2c 255\2c \.15\)\] {
  border-color: rgba(88,166,255,.15);
}

.border-\[rgba\(88\2c 166\2c 255\2c \.2\)\] {
  border-color: rgba(88,166,255,.2);
}

.border-\[var\(--line\)\] {
  border-color: var(--line);
}

.border-emerald-500\/20 {
  border-color: rgb(16 185 129 / 0.2);
}

.border-red-500\/20 {
  border-color: rgb(239 68 68 / 0.2);
}

.border-white\/10 {
  border-color: rgb(255 255 255 / 0.1);
}

.bg-\[\#30363d\] {
  --tw-bg-opacity: 1;
  background-color: rgb(48 54 61 / var(--tw-bg-opacity, 1));
}

.bg-\[\#3fb950\] {
  --tw-bg-opacity: 1;
  background-color: rgb(63 185 80 / var(--tw-bg-opacity, 1));
}

.bg-\[\#58a6ff\] {
  --tw-bg-opacity: 1;
  background-color: rgb(88 166 255 / var(--tw-bg-opacity, 1));
}

.bg-\[\#c9d1d9\] {
  --tw-bg-opacity: 1;
  background-color: rgb(201 209 217 / var(--tw-bg-opacity, 1));
}

.bg-\[rgba\(10\2c 14\2c 20\2c \.3\)\] {
  background-color: rgba(10,14,20,.3);
}

.bg-\[rgba\(10\2c 14\2c 20\2c \.4\)\] {
  background-color: rgba(10,14,20,.4);
}

.bg-\[rgba\(10\2c 14\2c 20\2c \.6\)\] {
  background-color: rgba(10,14,20,.6);
}

.bg-\[rgba\(10\2c 14\2c 20\2c \.8\)\] {
  background-color: rgba(10,14,20,.8);
}

.bg-\[rgba\(10\2c 14\2c 20\2c \.85\)\] {
  background-color: rgba(10,14,20,.85);
}

.bg-\[rgba\(10\2c 14\2c 20\2c \.9\)\] {
  background-color: rgba(10,14,20,.9);
}

.bg-\[rgba\(10\2c 14\2c 20\2c \.97\)\] {
  background-color: rgba(10,14,20,.97);
}

.bg-\[rgba\(240\2c 136\2c 62\2c \.08\)\] {
  background-color: rgba(240,136,62,.08);
}

.bg-\[rgba\(63\2c 185\2c 80\2c \.08\)\] {
  background-color: rgba(63,185,80,.08);
}

.bg-\[rgba\(88\2c 166\2c 255\2c \.05\)\] {
  background-color: rgba(88,166,255,.05);
}

.bg-\[rgba\(88\2c 166\2c 255\2c \.06\)\] {
  background-color: rgba(88,166,255,.06);
}

.bg-\[rgba\(88\2c 166\2c 255\2c \.08\)\] {
  background-color: rgba(88,166,255,.08);
}

.bg-\[rgba\(88\2c 166\2c 255\2c \.1\)\] {
  background-color: rgba(88,166,255,.1);
}

.bg-\[rgba\(88\2c 166\2c 255\2c \.12\)\] {
  background-color: rgba(88,166,255,.12);
}

.bg-\[rgba\(88\2c 166\2c 255\2c \.15\)\] {
  background-color: rgba(88,166,255,.15);
}

.bg-\[rgba\(88\2c 166\2c 255\2c \.18\)\] {
  background-color: rgba(88,166,255,.18);
}

.bg-black\/20 {
  background-color: rgb(0 0 0 / 0.2);
}

.bg-black\/30 {
  background-color: rgb(0 0 0 / 0.3);
}

.bg-black\/80 {
  background-color: rgb(0 0 0 / 0.8);
}

.bg-emerald-500\/10 {
  background-color: rgb(16 185 129 / 0.1);
}

.bg-red-500\/10 {
  background-color: rgb(239 68 68 / 0.1);
}

.bg-\[linear-gradient\(150deg\2c \#132036\2c \#0a0e14\)\] {
  background-image: linear-gradient(150deg,#132036,#0a0e14);
}

.bg-\[radial-gradient\(circle_at_20\%_20\%\2c rgba\(88\2c 166\2c 255\2c \.35\)\2c transparent_55\%\)\2c radial-gradient\(circle_at_80\%_80\%\2c rgba\(63\2c 185\2c 80\2c \.28\)\2c transparent_50\%\)\2c linear-gradient\(150deg\2c \#101b2e\2c \#0a0e14\)\] {
  background-image: radial-gradient(circle at 20% 20%,rgba(88,166,255,.35),transparent 55%),radial-gradient(circle at 80% 80%,rgba(63,185,80,.28),transparent 50%),linear-gradient(150deg,#101b2e,#0a0e14);
}

.bg-gradient-to-br {
  background-image: linear-gradient(to bottom right, var(--tw-gradient-stops));
}

.from-\[\#58a6ff\] {
  --tw-gradient-from: #58a6ff var(--tw-gradient-from-position);
  --tw-gradient-to: rgb(88 166 255 / 0) var(--tw-gradient-to-position);
  --tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to);
}

.from-\[rgba\(88\2c 166\2c 255\2c \.2\)\] {
  --tw-gradient-from: rgba(88,166,255,.2) var(--tw-gradient-from-position);
  --tw-gradient-to: rgba(88, 166, 255, 0) var(--tw-gradient-to-position);
  --tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to);
}

.to-\[\#3fb950\] {
  --tw-gradient-to: #3fb950 var(--tw-gradient-to-position);
}

.to-\[rgba\(63\2c 185\2c 80\2c \.1\)\] {
  --tw-gradient-to: rgba(63,185,80,.1) var(--tw-gradient-to-position);
}

.p-1 {
  padding: 0.25rem;
}

.p-2 {
  padding: 0.5rem;
}

.p-3 {
  padding: 0.75rem;
}

.p-4 {
  padding: 1rem;
}

.p-5 {
  padding: 1.25rem;
}

.p-6 {
  padding: 1.5rem;
}

.p-7 {
  padding: 1.75rem;
}

.p-8 {
  padding: 2rem;
}

.px-1 {
  padding-left: 0.25rem;
  padding-right: 0.25rem;
}

.px-2 {
  padding-left: 0.5rem;
  padding-right: 0.5rem;
}

.px-2\.5 {
  padding-left: 0.625rem;
  padding-right: 0.625rem;
}

.px-3 {
  padding-left: 0.75rem;
  padding-right: 0.75rem;
}

.px-4 {
  padding-left: 1rem;
  padding-right: 1rem;
}

.px-5 {
  padding-left: 1.25rem;
  padding-right: 1.25rem;
}

.px-6 {
  padding-left: 1.5rem;
  padding-right: 1.5rem;
}

.px-8 {
  padding-left: 2rem;
  padding-right: 2rem;
}

.py-0\.5 {
  padding-top: 0.125rem;
  padding-bottom: 0.125rem;
}

.py-1 {
  padding-top: 0.25rem;
  padding-bottom: 0.25rem;
}

.py-1\.5 {
  padding-top: 0.375rem;
  padding-bottom: 0.375rem;
}

.py-2 {
  padding-top: 0.5rem;
  padding-bottom: 0.5rem;
}

.py-2\.5 {
  padding-top: 0.625rem;
  padding-bottom: 0.625rem;
}

.py-3 {
  padding-top: 0.75rem;
  padding-bottom: 0.75rem;
}

.py-8 {
  padding-top: 2rem;
  padding-bottom: 2rem;
}

.pb-14 {
  padding-bottom: 3.5rem;
}

.pb-8 {
  padding-bottom: 2rem;
}

.pl-11 {
  padding-left: 2.75rem;
}

.pl-8 {
  padding-left: 2rem;
}

.pr-2 {
  padding-right: 0.5rem;
}

.pr-3 {
  padding-right: 0.75rem;
}

.pt-16 {
  padding-top: 4rem;
}

.pt-3 {
  padding-top: 0.75rem;
}

.pt-6 {
  padding-top: 1.5rem;
}

.pt-\[max\(1rem\2c var\(--safe-area-inset-top\)\)\] {
  padding-top: max(1rem,var(--safe-area-inset-top));
}

.text-left {
  text-align: left;
}

.text-center {
  text-align: center;
}

.font-mono {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
}

.text-2xl {
  font-size: 1.5rem;
  line-height: 2rem;
}

.text-3xl {
  font-size: 1.875rem;
  line-height: 2.25rem;
}

.text-\[0\.5rem\] {
  font-size: 0.5rem;
}

.text-\[0\.65rem\] {
  font-size: 0.65rem;
}

.text-\[0\.6rem\] {
  font-size: 0.6rem;
}

.text-\[0\.75rem\] {
  font-size: 0.75rem;
}

.text-\[0\.7rem\] {
  font-size: 0.7rem;
}

.text-\[0\.82rem\] {
  font-size: 0.82rem;
}

.text-\[0\.85rem\] {
  font-size: 0.85rem;
}

.text-\[0\.8rem\] {
  font-size: 0.8rem;
}

.text-\[0\.95rem\] {
  font-size: 0.95rem;
}

.text-\[0\.9rem\] {
  font-size: 0.9rem;
}

.text-\[1\.1rem\] {
  font-size: 1.1rem;
}

.text-\[1\.3rem\] {
  font-size: 1.3rem;
}

.text-\[1\.4rem\] {
  font-size: 1.4rem;
}

.text-\[1\.5rem\] {
  font-size: 1.5rem;
}

.text-\[1\.8rem\] {
  font-size: 1.8rem;
}

.text-\[clamp\(1\.25rem\2c 4vw\2c 1\.5rem\)\] {
  font-size: clamp(1.25rem,4vw,1.5rem);
}

.text-lg {
  font-size: 1.125rem;
  line-height: 1.75rem;
}

.text-sm {
  font-size: 0.875rem;
  line-height: 1.25rem;
}

.text-xl {
  font-size: 1.25rem;
  line-height: 1.75rem;
}

.text-xs {
  font-size: 0.75rem;
  line-height: 1rem;
}

.font-bold {
  font-weight: 700;
}

.font-medium {
  font-weight: 500;
}

.font-semibold {
  font-weight: 600;
}

.uppercase {
  text-transform: uppercase;
}

.italic {
  font-style: italic;
}

.leading-\[1\.7\] {
  line-height: 1.7;
}

.leading-\[1\.8\] {
  line-height: 1.8;
}

.leading-\[1\.9\] {
  line-height: 1.9;
}

.leading-relaxed {
  line-height: 1.625;
}

.leading-snug {
  line-height: 1.375;
}

.leading-tight {
  line-height: 1.25;
}

.tracking-\[2px\] {
  letter-spacing: 2px;
}

.tracking-tight {
  letter-spacing: -0.025em;
}

.tracking-wider {
  letter-spacing: 0.05em;
}

.tracking-widest {
  letter-spacing: 0.1em;
}

.text-\[\#0a0e14\] {
  --tw-text-opacity: 1;
  color: rgb(10 14 20 / var(--tw-text-opacity, 1));
}

.text-\[\#3fb950\] {
  --tw-text-opacity: 1;
  color: rgb(63 185 80 / var(--tw-text-opacity, 1));
}

.text-\[\#58a6ff\] {
  --tw-text-opacity: 1;
  color: rgb(88 166 255 / var(--tw-text-opacity, 1));
}

.text-\[\#6e7681\] {
  --tw-text-opacity: 1;
  color: rgb(110 118 129 / var(--tw-text-opacity, 1));
}

.text-\[\#8b949e\] {
  --tw-text-opacity: 1;
  color: rgb(139 148 158 / var(--tw-text-opacity, 1));
}

.text-\[\#b1bac4\] {
  --tw-text-opacity: 1;
  color: rgb(177 186 196 / var(--tw-text-opacity, 1));
}

.text-\[\#c9d1d9\] {
  --tw-text-opacity: 1;
  color: rgb(201 209 217 / var(--tw-text-opacity, 1));
}

.text-\[\#f0883e\] {
  --tw-text-opacity: 1;
  color: rgb(240 136 62 / var(--tw-text-opacity, 1));
}

.text-\[\#f0f6fc\] {
  --tw-text-opacity: 1;
  color: rgb(240 246 252 / var(--tw-text-opacity, 1));
}

.text-emerald-300 {
  --tw-text-opacity: 1;
  color: rgb(110 231 183 / var(--tw-text-opacity, 1));
}

.text-red-300 {
  --tw-text-opacity: 1;
  color: rgb(252 165 165 / var(--tw-text-opacity, 1));
}

.text-white {
  --tw-text-opacity: 1;
  color: rgb(255 255 255 / var(--tw-text-opacity, 1));
}

.text-white\/30 {
  color: rgb(255 255 255 / 0.3);
}

.text-white\/60 {
  color: rgb(255 255 255 / 0.6);
}

.underline {
  text-decoration-line: underline;
}

.opacity-60 {
  opacity: 0.6;
}

.shadow-\[0_0_18px_rgba\(88\2c 166\2c 255\2c \.4\)\] {
  --tw-shadow: 0 0 18px rgba(88,166,255,.4);
  --tw-shadow-colored: 0 0 18px var(--tw-shadow-color);
  box-shadow: var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow);
}

.shadow-lg {
  --tw-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
  --tw-shadow-colored: 0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);
  box-shadow: var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow);
}

.outline-none {
  outline: 2px solid transparent;
  outline-offset: 2px;
}

.blur-md {
  --tw-blur: blur(12px);
  filter: var(--tw-blur) var(--tw-brightness) var(--tw-contrast) var(--tw-grayscale) var(--tw-hue-rotate) var(--tw-invert) var(--tw-saturate) var(--tw-sepia) var(--tw-drop-shadow);
}

.filter {
  filter: var(--tw-blur) var(--tw-brightness) var(--tw-contrast) var(--tw-grayscale) var(--tw-hue-rotate) var(--tw-invert) var(--tw-saturate) var(--tw-sepia) var(--tw-drop-shadow);
}

.backdrop-blur {
  --tw-backdrop-blur: blur(8px);
  backdrop-filter: var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);
}

.backdrop-blur-xl {
  --tw-backdrop-blur: blur(24px);
  backdrop-filter: var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);
}

.transition {
  transition-property: color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 150ms;
}

.\[overflow-wrap\:anywhere\] {
  overflow-wrap: anywhere;
}

:root{
  --bg:#0a0e14;
  --surface:#111722;
  --surface-2:#0d131d;
  --line:rgba(88,166,255,.14);
  --text:#e6edf3;
  --muted:#b1bac4;
  --dim:#8b949e;
  --blue:#58a6ff;
  --green:#3fb950;
  --orange:#f0883e;
  --font:"Space Grotesk", ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
  --mono:ui-monospace, "SF Mono", Menlo, monospace;
}

*{
  box-sizing:border-box
}

html{
  scroll-behavior:smooth
}

body{
  margin:0;
  background:var(--bg);
  color:var(--text);
  font-family:var(--font);
  overflow-x:clip
}

body::before{
  content:"";
  position:fixed;
  inset:0;
  pointer-events:none;
  z-index:0;
  background:radial-gradient(ellipse at 10% 20%, rgba(88,166,255,.05) 0%, transparent 50%),radial-gradient(ellipse at 90% 80%, rgba(63,185,80,.05) 0%, transparent 50%);
  animation:neuralPulse 15s ease-in-out infinite
}

a{
  color:inherit
}

button,input,textarea{
  font-family:inherit
}

@keyframes pulse{
  0%,100%{
    opacity:.6;
    transform:scale(1)
  }

  50%{
    opacity:1;
    transform:scale(1.05)
  }
}

@keyframes neuralPulse{
  0%,100%{
    opacity:.55
  }

  50%{
    opacity:1
  }
}

@keyframes scrollTicker{
  0%{
    transform:translateX(0)
  }

  100%{
    transform:translateX(-50%)
  }
}

@keyframes fadeUp{
  0%{
    opacity:0;
    transform:translateY(24px) scale(.98)
  }

  100%{
    opacity:1;
    transform:translateY(0) scale(1)
  }
}

@keyframes fadeUpAI{
  0%{
    opacity:0;
    transform:translateY(24px) scale(.98)
  }

  100%{
    opacity:1;
    transform:translateY(0) scale(1)
  }
}

@keyframes fadeInService{
  0%{
    opacity:0;
    transform:translateY(12px)
  }

  100%{
    opacity:1;
    transform:translateY(0)
  }
}

@keyframes gradientShift{
  0%{
    background-position:0% 50%
  }

  50%{
    background-position:100% 50%
  }

  100%{
    background-position:0% 50%
  }
}

@keyframes dataFlow{
  0%{
    transform:translateY(110vh);
    opacity:0
  }

  10%{
    opacity:.35
  }

  90%{
    opacity:.25
  }

  100%{
    transform:translateY(-20vh);
    opacity:0
  }
}

.ticker-track{
  overflow:hidden
}

.ticker-slide{
  display:flex;
  width:-moz-max-content;
  width:max-content;
  white-space:nowrap;
  animation:scrollTicker 28s linear infinite
}

.ticker-track:hover .ticker-slide{
  animation-play-state:paused
}

.ticker-bar{
  top:calc(var(--safe-area-inset-top) + 72px)
}

@media (max-width:850px){
  .ticker-bar{
    top:calc(var(--safe-area-inset-top) + 62px)
  }
}

@media (max-width:580px){
  .ticker-label-text{
    display:none
  }
}

.fade-up,.slide-active{
  animation:fadeUpAI .7s cubic-bezier(.2,.9,.4,1) forwards
}

.show-service{
  animation:fadeInService .5s ease forwards
}

.pulse{
  animation:pulse 2s ease-in-out infinite
}

.gradient-text{
  background:linear-gradient(135deg,#58a6ff,#3fb950,#58a6ff);
  background-size:200% 200%;
  -webkit-background-clip:text;
  background-clip:text;
  color:transparent;
  animation:gradientShift 3s ease-in-out infinite
}

.panel{
  background:rgba(10,14,20,.6);
  backdrop-filter:blur(12px);
  border:1px solid rgba(88,166,255,.08);
  border-radius:16px;
  box-shadow:0 8px 40px rgba(0,0,0,.3)
}

.card{
  position:relative;
  overflow:hidden;
  background:rgba(10,14,20,.5);
  backdrop-filter:blur(12px);
  border:1px solid rgba(88,166,255,.06);
  border-radius:14px;
  transition:.4s
}

.card::before{
  content:"";
  position:absolute;
  top:0;
  left:0;
  right:0;
  height:2px;
  background:linear-gradient(90deg,#58a6ff,#3fb950);
  opacity:0;
  transition:.4s
}

.card:hover{
  border-color:rgba(88,166,255,.15);
  transform:translateY(-4px);
  background:rgba(10,14,20,.7);
  box-shadow:0 12px 32px rgba(0,0,0,.28)
}

.card:hover::before{
  opacity:1
}

.hero-image{
  transition:transform .6s ease
}

.hero-image:hover{
  transform:scale(1.05)
}

.data-stream{
  position:fixed;
  inset:0;
  pointer-events:none;
  overflow:hidden;
  z-index:0
}

.data-stream span{
  position:absolute;
  top:0;
  color:rgba(88,166,255,.22);
  font-family:var(--mono);
  animation:dataFlow linear infinite
}

::-webkit-scrollbar{
  width:10px;
  height:10px
}

::-webkit-scrollbar-thumb{
  background:#253044;
  border-radius:20px
}

.placeholder\:text-\[\#6e7681\]::-moz-placeholder {
  --tw-text-opacity: 1;
  color: rgb(110 118 129 / var(--tw-text-opacity, 1));
}

.placeholder\:text-\[\#6e7681\]::placeholder {
  --tw-text-opacity: 1;
  color: rgb(110 118 129 / var(--tw-text-opacity, 1));
}

.hover\:bg-\[rgba\(88\2c 166\2c 255\2c \.05\)\]:hover {
  background-color: rgba(88,166,255,.05);
}

.hover\:bg-\[rgba\(88\2c 166\2c 255\2c \.12\)\]:hover {
  background-color: rgba(88,166,255,.12);
}

.hover\:bg-\[rgba\(88\2c 166\2c 255\2c \.15\)\]:hover {
  background-color: rgba(88,166,255,.15);
}

.hover\:bg-\[rgba\(88\2c 166\2c 255\2c \.35\)\]:hover {
  background-color: rgba(88,166,255,.35);
}

.hover\:text-\[\#58a6ff\]:hover {
  --tw-text-opacity: 1;
  color: rgb(88 166 255 / var(--tw-text-opacity, 1));
}

.hover\:text-white:hover {
  --tw-text-opacity: 1;
  color: rgb(255 255 255 / var(--tw-text-opacity, 1));
}

.focus\:border-\[\#58a6ff\]:focus {
  --tw-border-opacity: 1;
  border-color: rgb(88 166 255 / var(--tw-border-opacity, 1));
}

.focus\:border-\[rgba\(88\2c 166\2c 255\2c \.15\)\]:focus {
  border-color: rgba(88,166,255,.15);
}

.focus\:border-\[rgba\(88\2c 166\2c 255\2c \.2\)\]:focus {
  border-color: rgba(88,166,255,.2);
}

.disabled\:opacity-60:disabled {
  opacity: 0.6;
}

@media (max-width: 820px) {
  .max-\[820px\]\:max-h-\[320px\] {
    max-height: 320px;
  }
}

@media (min-width: 640px) {
  .sm\:max-w-\[400px\] {
    max-width: 400px;
  }

  .sm\:grid-cols-2 {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .sm\:p-12 {
    padding: 3rem;
  }

  .sm\:p-9 {
    padding: 2.25rem;
  }

  .sm\:px-6 {
    padding-left: 1.5rem;
    padding-right: 1.5rem;
  }

  .sm\:py-11 {
    padding-top: 2.75rem;
    padding-bottom: 2.75rem;
  }

  .sm\:pb-14 {
    padding-bottom: 3.5rem;
  }

  .sm\:text-\[1\.8rem\] {
    font-size: 1.8rem;
  }
}

@media (min-width: 768px) {
  .md\:grid-cols-2 {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (min-width: 821px) {
  .min-\[821px\]\:min-h-\[380px\] {
    min-height: 380px;
  }

  .min-\[821px\]\:max-w-\[30\%\] {
    max-width: 30%;
  }

  .min-\[821px\]\:flex-row {
    flex-direction: row;
  }

  .min-\[821px\]\:items-stretch {
    align-items: stretch;
  }
}

@media (min-width: 851px) {
  .min-\[851px\]\:flex {
    display: flex;
  }

  .min-\[851px\]\:hidden {
    display: none;
  }
}

@media (min-width: 1024px) {
  .lg\:grid-cols-2 {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .lg\:grid-cols-3 {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .lg\:grid-cols-\[2fr_1fr_1fr_1fr_1fr\] {
    grid-template-columns: 2fr 1fr 1fr 1fr 1fr;
  }
}

.\[\&_mark\]\:rounded mark {
  border-radius: 0.25rem;
}

.\[\&_mark\]\:bg-\[rgba\(88\2c 166\2c 255\2c \.12\)\] mark {
  background-color: rgba(88,166,255,.12);
}

.\[\&_mark\]\:px-1\.5 mark {
  padding-left: 0.375rem;
  padding-right: 0.375rem;
}

.\[\&_mark\]\:font-semibold mark {
  font-weight: 600;
}

.\[\&_mark\]\:text-\[\#58a6ff\] mark {
  --tw-text-opacity: 1;
  color: rgb(88 166 255 / var(--tw-text-opacity, 1));
}
</style>
</head>
<body>
  <div id="root"></div>
  
  <script type="module">var Nf=Object.create;var{getPrototypeOf:Ef,defineProperty:Mo,getOwnPropertyNames:Cf}=Object;var _f=Object.prototype.hasOwnProperty;var Ue=(e,t,n)=>{n=e!=null?Nf(Ef(e)):{};let r=t||!e||!e.__esModule?Mo(n,"default",{value:e,enumerable:!0}):n;for(let l of Cf(e))if(!_f.call(r,l))Mo(r,l,{get:()=>e[l],enumerable:!0});return r};var al=(e,t)=>()=>(t||e((t={exports:{}}).exports,t),t.exports);var Pf=(e,t)=>{for(var n in t)Mo(e,n,{get:t[n],enumerable:!0,configurable:!0,set:(r)=>t[n]=()=>r})};var zf=(e,t)=>()=>(e&&(t=e(e=0)),t);var zt=al((Uf)=>{var Bn=Symbol.for("react.element"),Tf=Symbol.for("react.portal"),If=Symbol.for("react.fragment"),Af=Symbol.for("react.strict_mode"),Df=Symbol.for("react.profiler"),Of=Symbol.for("react.provider"),Mf=Symbol.for("react.context"),Ff=Symbol.for("react.forward_ref"),Rf=Symbol.for("react.suspense"),bf=Symbol.for("react.memo"),Bf=Symbol.for("react.lazy"),hu=Symbol.iterator;function Lf(e){if(e===null||typeof e!=="object")return null;return e=hu&&e[hu]||e["@@iterator"],typeof e==="function"?e:null}var yu={isMounted:function(){return!1},enqueueForceUpdate:function(){},enqueueReplaceState:function(){},enqueueSetState:function(){}},wu=Object.assign,ku={};function Gt(e,t,n){this.props=e,this.context=t,this.refs=ku,this.updater=n||yu}Gt.prototype.isReactComponent={};Gt.prototype.setState=function(e,t){if(typeof e!=="object"&&typeof e!=="function"&&e!=null)throw Error("setState(...): takes an object of state variables to update or a function which returns an object of state variables.");this.updater.enqueueSetState(this,e,t,"setState")};Gt.prototype.forceUpdate=function(e){this.updater.enqueueForceUpdate(this,e,"forceUpdate")};function Su(){}Su.prototype=Gt.prototype;function Ro(e,t,n){this.props=e,this.context=t,this.refs=ku,this.updater=n||yu}var bo=Ro.prototype=new Su;bo.constructor=Ro;wu(bo,Gt.prototype);bo.isPureReactComponent=!0;var vu=Array.isArray,xu=Object.prototype.hasOwnProperty,Bo={current:null},Nu={key:!0,ref:!0,__self:!0,__source:!0};function Eu(e,t,n){var r,l={},o=null,i=null;if(t!=null)for(r in t.ref!==void 0&&(i=t.ref),t.key!==void 0&&(o=""+t.key),t)xu.call(t,r)&&!Nu.hasOwnProperty(r)&&(l[r]=t[r]);var a=arguments.length-2;if(a===1)l.children=n;else if(1<a){for(var u=Array(a),d=0;d<a;d++)u[d]=arguments[d+2];l.children=u}if(e&&e.defaultProps)for(r in a=e.defaultProps,a)l[r]===void 0&&(l[r]=a[r]);return{$$typeof:Bn,type:e,key:o,ref:i,props:l,_owner:Bo.current}}function Vf(e,t){return{$$typeof:Bn,type:e.type,key:t,ref:e.ref,props:e.props,_owner:e._owner}}function Lo(e){return typeof e==="object"&&e!==null&&e.$$typeof===Bn}function $f(e){var t={"=":"=0",":":"=2"};return"$"+e.replace(/[=:]/g,function(n){return t[n]})}var gu=/\/+/g;function Fo(e,t){return typeof e==="object"&&e!==null&&e.key!=null?$f(""+e.key):t.toString(36)}function sl(e,t,n,r,l){var o=typeof e;if(o==="undefined"||o==="boolean")e=null;var i=!1;if(e===null)i=!0;else switch(o){case"string":case"number":i=!0;break;case"object":switch(e.$$typeof){case Bn:case Tf:i=!0}}if(i)return i=e,l=l(i),e=r===""?"."+Fo(i,0):r,vu(l)?(n="",e!=null&&(n=e.replace(gu,"$&/")+"/"),sl(l,t,n,"",function(d){return d})):l!=null&&(Lo(l)&&(l=Vf(l,n+(!l.key||i&&i.key===l.key?"":(""+l.key).replace(gu,"$&/")+"/")+e)),t.push(l)),1;if(i=0,r=r===""?".":r+":",vu(e))for(var a=0;a<e.length;a++){o=e[a];var u=r+Fo(o,a);i+=sl(o,t,n,u,l)}else if(u=Lf(e),typeof u==="function")for(e=u.call(e),a=0;!(o=e.next()).done;)o=o.value,u=r+Fo(o,a++),i+=sl(o,t,n,u,l);else if(o==="object")throw t=String(e),Error("Objects are not valid as a React child (found: "+(t==="[object Object]"?"object with keys {"+Object.keys(e).join(", ")+"}":t)+"). If you meant to render a collection of children, use an array instead.");return i}function ul(e,t,n){if(e==null)return e;var r=[],l=0;return sl(e,r,"","",function(o){return t.call(n,o,l++)}),r}function Wf(e){if(e._status===-1){var t=e._result;t=t(),t.then(function(n){if(e._status===0||e._status===-1)e._status=1,e._result=n},function(n){if(e._status===0||e._status===-1)e._status=2,e._result=n}),e._status===-1&&(e._status=0,e._result=t)}if(e._status===1)return e._result.default;throw e._result}var ie={current:null},cl={transition:null},Hf={ReactCurrentDispatcher:ie,ReactCurrentBatchConfig:cl,ReactCurrentOwner:Bo};function Cu(){throw Error("act(...) is not supported in production builds of React.")}Uf.Children={map:ul,forEach:function(e,t,n){ul(e,function(){t.apply(this,arguments)},n)},count:function(e){var t=0;return ul(e,function(){t++}),t},toArray:function(e){return ul(e,function(t){return t})||[]},only:function(e){if(!Lo(e))throw Error("React.Children.only expected to receive a single React element child.");return e}};Uf.Component=Gt;Uf.Fragment=If;Uf.Profiler=Df;Uf.PureComponent=Ro;Uf.StrictMode=Af;Uf.Suspense=Rf;Uf.__SECRET_INTERNALS_DO_NOT_USE_OR_YOU_WILL_BE_FIRED=Hf;Uf.act=Cu;Uf.cloneElement=function(e,t,n){if(e===null||e===void 0)throw Error("React.cloneElement(...): The argument must be a React element, but you passed "+e+".");var r=wu({},e.props),l=e.key,o=e.ref,i=e._owner;if(t!=null){if(t.ref!==void 0&&(o=t.ref,i=Bo.current),t.key!==void 0&&(l=""+t.key),e.type&&e.type.defaultProps)var a=e.type.defaultProps;for(u in t)xu.call(t,u)&&!Nu.hasOwnProperty(u)&&(r[u]=t[u]===void 0&&a!==void 0?a[u]:t[u])}var u=arguments.length-2;if(u===1)r.children=n;else if(1<u){a=Array(u);for(var d=0;d<u;d++)a[d]=arguments[d+2];r.children=a}return{$$typeof:Bn,type:e.type,key:l,ref:o,props:r,_owner:i}};Uf.createContext=function(e){return e={$$typeof:Mf,_currentValue:e,_currentValue2:e,_threadCount:0,Provider:null,Consumer:null,_defaultValue:null,_globalName:null},e.Provider={$$typeof:Of,_context:e},e.Consumer=e};Uf.createElement=Eu;Uf.createFactory=function(e){var t=Eu.bind(null,e);return t.type=e,t};Uf.createRef=function(){return{current:null}};Uf.forwardRef=function(e){return{$$typeof:Ff,render:e}};Uf.isValidElement=Lo;Uf.lazy=function(e){return{$$typeof:Bf,_payload:{_status:-1,_result:e},_init:Wf}};Uf.memo=function(e,t){return{$$typeof:bf,type:e,compare:t===void 0?null:t}};Uf.startTransition=function(e){var t=cl.transition;cl.transition={};try{e()}finally{cl.transition=t}};Uf.unstable_act=Cu;Uf.useCallback=function(e,t){return ie.current.useCallback(e,t)};Uf.useContext=function(e){return ie.current.useContext(e)};Uf.useDebugValue=function(){};Uf.useDeferredValue=function(e){return ie.current.useDeferredValue(e)};Uf.useEffect=function(e,t){return ie.current.useEffect(e,t)};Uf.useId=function(){return ie.current.useId()};Uf.useImperativeHandle=function(e,t,n){return ie.current.useImperativeHandle(e,t,n)};Uf.useInsertionEffect=function(e,t){return ie.current.useInsertionEffect(e,t)};Uf.useLayoutEffect=function(e,t){return ie.current.useLayoutEffect(e,t)};Uf.useMemo=function(e,t){return ie.current.useMemo(e,t)};Uf.useReducer=function(e,t,n){return ie.current.useReducer(e,t,n)};Uf.useRef=function(e){return ie.current.useRef(e)};Uf.useState=function(e){return ie.current.useState(e)};Uf.useSyncExternalStore=function(e,t,n){return ie.current.useSyncExternalStore(e,t,n)};Uf.useTransition=function(){return ie.current.useTransition()};Uf.version="18.3.1"});var Du=al((zp)=>{function $o(e,t){var n=e.length;e.push(t);e:for(;0<n;){var r=n-1>>>1,l=e[r];if(0<dl(l,t))e[r]=t,e[n]=l,n=r;else break e}}function ze(e){return e.length===0?null:e[0]}function hl(e){if(e.length===0)return null;var t=e[0],n=e.pop();if(n!==t){e[0]=n;e:for(var r=0,l=e.length,o=l>>>1;r<o;){var i=2*(r+1)-1,a=e[i],u=i+1,d=e[u];if(0>dl(a,n))u<l&&0>dl(d,a)?(e[r]=d,e[u]=n,r=u):(e[r]=a,e[i]=n,r=i);else if(u<l&&0>dl(d,n))e[r]=d,e[u]=n,r=u;else break e}}return t}function dl(e,t){var n=e.sortIndex-t.sortIndex;return n!==0?n:e.id-t.id}if(typeof performance==="object"&&typeof performance.now==="function")Wo=performance,zp.unstable_now=function(){return Wo.now()};else fl=Date,Ho=fl.now(),zp.unstable_now=function(){return fl.now()-Ho};var Wo,fl,Ho,be=[],rt=[],Pp=1,Se=null,te=3,vl=!1,Tt=!1,Vn=!1,Pu=typeof setTimeout==="function"?setTimeout:null,zu=typeof clearTimeout==="function"?clearTimeout:null,_u=typeof setImmediate<"u"?setImmediate:null;typeof navigator<"u"&&navigator.scheduling!==void 0&&navigator.scheduling.isInputPending!==void 0&&navigator.scheduling.isInputPending.bind(navigator.scheduling);function Uo(e){for(var t=ze(rt);t!==null;){if(t.callback===null)hl(rt);else if(t.startTime<=e)hl(rt),t.sortIndex=t.expirationTime,$o(be,t);else break;t=ze(rt)}}function Ko(e){if(Vn=!1,Uo(e),!Tt)if(ze(be)!==null)Tt=!0,Xo(Yo);else{var t=ze(rt);t!==null&&Go(Ko,t.startTime-e)}}function Yo(e,t){Tt=!1,Vn&&(Vn=!1,zu($n),$n=-1),vl=!0;var n=te;try{Uo(t);for(Se=ze(be);Se!==null&&(!(Se.expirationTime>t)||e&&!Au());){var r=Se.callback;if(typeof r==="function"){Se.callback=null,te=Se.priorityLevel;var l=r(Se.expirationTime<=t);t=zp.unstable_now(),typeof l==="function"?Se.callback=l:Se===ze(be)&&hl(be),Uo(t)}else hl(be);Se=ze(be)}if(Se!==null)var o=!0;else{var i=ze(rt);i!==null&&Go(Ko,i.startTime-t),o=!1}return o}finally{Se=null,te=n,vl=!1}}var gl=!1,pl=null,$n=-1,Tu=5,Iu=-1;function Au(){return zp.unstable_now()-Iu<Tu?!1:!0}function Vo(){if(pl!==null){var e=zp.unstable_now();Iu=e;var t=!0;try{t=pl(!0,e)}finally{t?Ln():(gl=!1,pl=null)}}else gl=!1}var Ln;if(typeof _u==="function")Ln=function(){_u(Vo)};else if(typeof MessageChannel<"u")ml=new MessageChannel,Qo=ml.port2,ml.port1.onmessage=Vo,Ln=function(){Qo.postMessage(null)};else Ln=function(){Pu(Vo,0)};var ml,Qo;function Xo(e){pl=e,gl||(gl=!0,Ln())}function Go(e,t){$n=Pu(function(){e(zp.unstable_now())},t)}zp.unstable_IdlePriority=5;zp.unstable_ImmediatePriority=1;zp.unstable_LowPriority=4;zp.unstable_NormalPriority=3;zp.unstable_Profiling=null;zp.unstable_UserBlockingPriority=2;zp.unstable_cancelCallback=function(e){e.callback=null};zp.unstable_continueExecution=function(){Tt||vl||(Tt=!0,Xo(Yo))};zp.unstable_forceFrameRate=function(e){0>e||125<e?console.error("forceFrameRate takes a positive int between 0 and 125, forcing frame rates higher than 125 fps is not supported"):Tu=0<e?Math.floor(1000/e):5};zp.unstable_getCurrentPriorityLevel=function(){return te};zp.unstable_getFirstCallbackNode=function(){return ze(be)};zp.unstable_next=function(e){switch(te){case 1:case 2:case 3:var t=3;break;default:t=te}var n=te;te=t;try{return e()}finally{te=n}};zp.unstable_pauseExecution=function(){};zp.unstable_requestPaint=function(){};zp.unstable_runWithPriority=function(e,t){switch(e){case 1:case 2:case 3:case 4:case 5:break;default:e=3}var n=te;te=e;try{return t()}finally{te=n}};zp.unstable_scheduleCallback=function(e,t,n){var r=zp.unstable_now();switch(typeof n==="object"&&n!==null?(n=n.delay,n=typeof n==="number"&&0<n?r+n:r):n=r,e){case 1:var l=-1;break;case 2:l=250;break;case 5:l=1073741823;break;case 4:l=1e4;break;default:l=5000}return l=n+l,e={id:Pp++,callback:t,priorityLevel:e,startTime:n,expirationTime:l,sortIndex:-1},n>r?(e.sortIndex=n,$o(rt,e),ze(be)===null&&e===ze(rt)&&(Vn?(zu($n),$n=-1):Vn=!0,Go(Ko,n-r))):(e.sortIndex=l,$o(be,e),Tt||vl||(Tt=!0,Xo(Yo))),e};zp.unstable_shouldYield=Au;zp.unstable_wrapCallback=function(e){var t=te;return function(){var n=te;te=t;try{return e.apply(this,arguments)}finally{te=n}}}});var tu={};Pf(tu,{version:()=>Kd,unstable_renderSubtreeIntoContainer:()=>Qd,unstable_batchedUpdates:()=>Ud,unmountComponentAtNode:()=>Hd,render:()=>Wd,hydrateRoot:()=>$d,hydrate:()=>Vd,flushSync:()=>Ld,findDOMNode:()=>Bd,createRoot:()=>bd,createPortal:()=>Rd,__SECRET_INTERNALS_DO_NOT_USE_OR_YOU_WILL_BE_FIRED:()=>Fd});function k(e){for(var t="https://reactjs.org/docs/error-decoder.html?invariant="+e,n=1;n<arguments.length;n++)t+="&args[]="+encodeURIComponent(arguments[n]);return"Minified React error #"+e+"; visit "+t+" for the full message or use the non-minified dev environment for full errors and additional helpful warnings."}function Ht(e,t){yn(e,t),yn(e+"Capture",t)}function yn(e,t){fr[e]=t;for(e=0;e<t.length;e++)Bs.add(t[e])}function Xp(e){if(gi.call(Mu,e))return!0;if(gi.call(Ou,e))return!1;if(Yp.test(e))return Mu[e]=!0;return Ou[e]=!0,!1}function Gp(e,t,n,r){if(n!==null&&n.type===0)return!1;switch(typeof t){case"function":case"symbol":return!0;case"boolean":if(r)return!1;if(n!==null)return!n.acceptsBooleans;return e=e.toLowerCase().slice(0,5),e!=="data-"&&e!=="aria-";default:return!1}}function Zp(e,t,n,r){if(t===null||typeof t>"u"||Gp(e,t,n,r))return!0;if(r)return!1;if(n!==null)switch(n.type){case 3:return!t;case 4:return t===!1;case 5:return isNaN(t);case 6:return isNaN(t)||1>t}return!1}function se(e,t,n,r,l,o,i){this.acceptsBooleans=t===2||t===3||t===4,this.attributeName=r,this.attributeNamespace=l,this.mustUseProperty=n,this.propertyName=e,this.type=t,this.sanitizeURL=o,this.removeEmptyString=i}function fa(e){return e[1].toUpperCase()}function pa(e,t,n,r){var l=ee.hasOwnProperty(t)?ee[t]:null;if(l!==null?l.type!==0:r||!(2<t.length)||t[0]!=="o"&&t[0]!=="O"||t[1]!=="n"&&t[1]!=="N")Zp(t,n,l,r)&&(n=null),r||l===null?Xp(t)&&(n===null?e.removeAttribute(t):e.setAttribute(t,""+n)):l.mustUseProperty?e[l.propertyName]=n===null?l.type===3?!1:"":n:(t=l.attributeName,r=l.attributeNamespace,n===null?e.removeAttribute(t):(l=l.type,n=l===3||l===4&&n===!0?"":""+n,r?e.setAttributeNS(r,t,n):e.setAttribute(t,n)))}function Wn(e){if(e===null||typeof e!=="object")return null;return e=Fu&&e[Fu]||e["@@iterator"],typeof e==="function"?e:null}function Gn(e){if(Zo===void 0)try{throw Error()}catch(n){var t=n.stack.trim().match(/\n( *(at )?)/);Zo=t&&t[1]||""}return`
`+Zo+e}function qo(e,t){if(!e||Jo)return"";Jo=!0;var n=Error.prepareStackTrace;Error.prepareStackTrace=void 0;try{if(t)if(t=function(){throw Error()},Object.defineProperty(t.prototype,"props",{set:function(){throw Error()}}),typeof Reflect==="object"&&Reflect.construct){try{Reflect.construct(t,[])}catch(d){var r=d}Reflect.construct(e,[],t)}else{try{t.call()}catch(d){r=d}e.call(t.prototype)}else{try{throw Error()}catch(d){r=d}e()}}catch(d){if(d&&r&&typeof d.stack==="string"){for(var l=d.stack.split(`
`),o=r.stack.split(`
`),i=l.length-1,a=o.length-1;1<=i&&0<=a&&l[i]!==o[a];)a--;for(;1<=i&&0<=a;i--,a--)if(l[i]!==o[a]){if(i!==1||a!==1)do if(i--,a--,0>a||l[i]!==o[a]){var u=`
`+l[i].replace(" at new "," at ");return e.displayName&&u.includes("<anonymous>")&&(u=u.replace("<anonymous>",e.displayName)),u}while(1<=i&&0<=a);break}}}finally{Jo=!1,Error.prepareStackTrace=n}return(e=e?e.displayName||e.name:"")?Gn(e):""}function Jp(e){switch(e.tag){case 5:return Gn(e.type);case 16:return Gn("Lazy");case 13:return Gn("Suspense");case 19:return Gn("SuspenseList");case 0:case 2:case 15:return e=qo(e.type,!1),e;case 11:return e=qo(e.type.render,!1),e;case 1:return e=qo(e.type,!0),e;default:return""}}function Si(e){if(e==null)return null;if(typeof e==="function")return e.displayName||e.name||null;if(typeof e==="string")return e;switch(e){case en:return"Fragment";case jt:return"Portal";case yi:return"Profiler";case ma:return"StrictMode";case wi:return"Suspense";case ki:return"SuspenseList"}if(typeof e==="object")switch(e.$$typeof){case Vs:return(e.displayName||"Context")+".Consumer";case Ls:return(e._context.displayName||"Context")+".Provider";case ha:var t=e.render;return e=e.displayName,e||(e=t.displayName||t.name||"",e=e!==""?"ForwardRef("+e+")":"ForwardRef"),e;case va:return t=e.displayName||null,t!==null?t:Si(e.type)||"Memo";case ot:t=e._payload,e=e._init;try{return Si(e(t))}catch(n){}}return null}function qp(e){var t=e.type;switch(e.tag){case 24:return"Cache";case 9:return(t.displayName||"Context")+".Consumer";case 10:return(t._context.displayName||"Context")+".Provider";case 18:return"DehydratedFragment";case 11:return e=t.render,e=e.displayName||e.name||"",t.displayName||(e!==""?"ForwardRef("+e+")":"ForwardRef");case 7:return"Fragment";case 5:return t;case 4:return"Portal";case 3:return"Root";case 6:return"Text";case 16:return Si(t);case 8:return t===ma?"StrictMode":"Mode";case 22:return"Offscreen";case 12:return"Profiler";case 21:return"Scope";case 13:return"Suspense";case 19:return"SuspenseList";case 25:return"TracingMarker";case 1:case 0:case 17:case 2:case 14:case 15:if(typeof t==="function")return t.displayName||t.name||null;if(typeof t==="string")return t}return null}function wt(e){switch(typeof e){case"boolean":case"number":case"string":case"undefined":return e;case"object":return e;default:return""}}function Ws(e){var t=e.type;return(e=e.nodeName)&&e.toLowerCase()==="input"&&(t==="checkbox"||t==="radio")}function jp(e){var t=Ws(e)?"checked":"value",n=Object.getOwnPropertyDescriptor(e.constructor.prototype,t),r=""+e[t];if(!e.hasOwnProperty(t)&&typeof n<"u"&&typeof n.get==="function"&&typeof n.set==="function"){var{get:l,set:o}=n;return Object.defineProperty(e,t,{configurable:!0,get:function(){return l.call(this)},set:function(i){r=""+i,o.call(this,i)}}),Object.defineProperty(e,t,{enumerable:n.enumerable}),{getValue:function(){return r},setValue:function(i){r=""+i},stopTracking:function(){e._valueTracker=null,delete e[t]}}}}function wl(e){e._valueTracker||(e._valueTracker=jp(e))}function Hs(e){if(!e)return!1;var t=e._valueTracker;if(!t)return!0;var n=t.getValue(),r="";return e&&(r=Ws(e)?e.checked?"true":"false":e.value),e=r,e!==n?(t.setValue(e),!0):!1}function Ul(e){if(e=e||(typeof document<"u"?document:void 0),typeof e>"u")return null;try{return e.activeElement||e.body}catch(t){return e.body}}function xi(e,t){var n=t.checked;return H({},t,{defaultChecked:void 0,defaultValue:void 0,value:void 0,checked:n!=null?n:e._wrapperState.initialChecked})}function Ru(e,t){var n=t.defaultValue==null?"":t.defaultValue,r=t.checked!=null?t.checked:t.defaultChecked;n=wt(t.value!=null?t.value:n),e._wrapperState={initialChecked:r,initialValue:n,controlled:t.type==="checkbox"||t.type==="radio"?t.checked!=null:t.value!=null}}function Us(e,t){t=t.checked,t!=null&&pa(e,"checked",t,!1)}function Ni(e,t){Us(e,t);var n=wt(t.value),r=t.type;if(n!=null)if(r==="number"){if(n===0&&e.value===""||e.value!=n)e.value=""+n}else e.value!==""+n&&(e.value=""+n);else if(r==="submit"||r==="reset"){e.removeAttribute("value");return}t.hasOwnProperty("value")?Ei(e,t.type,n):t.hasOwnProperty("defaultValue")&&Ei(e,t.type,wt(t.defaultValue)),t.checked==null&&t.defaultChecked!=null&&(e.defaultChecked=!!t.defaultChecked)}function bu(e,t,n){if(t.hasOwnProperty("value")||t.hasOwnProperty("defaultValue")){var r=t.type;if(!(r!=="submit"&&r!=="reset"||t.value!==void 0&&t.value!==null))return;t=""+e._wrapperState.initialValue,n||t===e.value||(e.value=t),e.defaultValue=t}n=e.name,n!==""&&(e.name=""),e.defaultChecked=!!e._wrapperState.initialChecked,n!==""&&(e.name=n)}function Ei(e,t,n){if(t!=="number"||Ul(e.ownerDocument)!==e)n==null?e.defaultValue=""+e._wrapperState.initialValue:e.defaultValue!==""+n&&(e.defaultValue=""+n)}function fn(e,t,n,r){if(e=e.options,t){t={};for(var l=0;l<n.length;l++)t["$"+n[l]]=!0;for(n=0;n<e.length;n++)l=t.hasOwnProperty("$"+e[n].value),e[n].selected!==l&&(e[n].selected=l),l&&r&&(e[n].defaultSelected=!0)}else{n=""+wt(n),t=null;for(l=0;l<e.length;l++){if(e[l].value===n){e[l].selected=!0,r&&(e[l].defaultSelected=!0);return}t!==null||e[l].disabled||(t=e[l])}t!==null&&(t.selected=!0)}}function Ci(e,t){if(t.dangerouslySetInnerHTML!=null)throw Error(k(91));return H({},t,{value:void 0,defaultValue:void 0,children:""+e._wrapperState.initialValue})}function Bu(e,t){var n=t.value;if(n==null){if(n=t.children,t=t.defaultValue,n!=null){if(t!=null)throw Error(k(92));if(Zn(n)){if(1<n.length)throw Error(k(93));n=n[0]}t=n}t==null&&(t=""),n=t}e._wrapperState={initialValue:wt(n)}}function Qs(e,t){var n=wt(t.value),r=wt(t.defaultValue);n!=null&&(n=""+n,n!==e.value&&(e.value=n),t.defaultValue==null&&e.defaultValue!==n&&(e.defaultValue=n)),r!=null&&(e.defaultValue=""+r)}function Lu(e){var t=e.textContent;t===e._wrapperState.initialValue&&t!==""&&t!==null&&(e.value=t)}function Ks(e){switch(e){case"svg":return"http://www.w3.org/2000/svg";case"math":return"http://www.w3.org/1998/Math/MathML";default:return"http://www.w3.org/1999/xhtml"}}function _i(e,t){return e==null||e==="http://www.w3.org/1999/xhtml"?Ks(t):e==="http://www.w3.org/2000/svg"&&t==="foreignObject"?"http://www.w3.org/1999/xhtml":e}function pr(e,t){if(t){var n=e.firstChild;if(n&&n===e.lastChild&&n.nodeType===3){n.nodeValue=t;return}}e.textContent=t}function Xs(e,t,n){return t==null||typeof t==="boolean"||t===""?"":n||typeof t!=="number"||t===0||rr.hasOwnProperty(e)&&rr[e]?(""+t).trim():t+"px"}function Gs(e,t){e=e.style;for(var n in t)if(t.hasOwnProperty(n)){var r=n.indexOf("--")===0,l=Xs(n,t[n],r);n==="float"&&(n="cssFloat"),r?e.setProperty(n,l):e[n]=l}}function Pi(e,t){if(t){if(tm[e]&&(t.children!=null||t.dangerouslySetInnerHTML!=null))throw Error(k(137,e));if(t.dangerouslySetInnerHTML!=null){if(t.children!=null)throw Error(k(60));if(typeof t.dangerouslySetInnerHTML!=="object"||!("__html"in t.dangerouslySetInnerHTML))throw Error(k(61))}if(t.style!=null&&typeof t.style!=="object")throw Error(k(62))}}function zi(e,t){if(e.indexOf("-")===-1)return typeof t.is==="string";switch(e){case"annotation-xml":case"color-profile":case"font-face":case"font-face-src":case"font-face-uri":case"font-face-format":case"font-face-name":case"missing-glyph":return!1;default:return!0}}function ga(e){return e=e.target||e.srcElement||window,e.correspondingUseElement&&(e=e.correspondingUseElement),e.nodeType===3?e.parentNode:e}function Vu(e){if(e=Ar(e)){if(typeof Ii!=="function")throw Error(k(280));var t=e.stateNode;t&&(t=wo(t),Ii(e.stateNode,e.type,t))}}function Zs(e){pn?mn?mn.push(e):mn=[e]:pn=e}function Js(){if(pn){var e=pn,t=mn;if(mn=pn=null,Vu(e),t)for(e=0;e<t.length;e++)Vu(t[e])}}function qs(e,t){return e(t)}function js(){}function ec(e,t,n){if(jo)return e(t,n);jo=!0;try{return qs(e,t,n)}finally{if(jo=!1,pn!==null||mn!==null)js(),Js()}}function mr(e,t){var n=e.stateNode;if(n===null)return null;var r=wo(n);if(r===null)return null;n=r[t];e:switch(t){case"onClick":case"onClickCapture":case"onDoubleClick":case"onDoubleClickCapture":case"onMouseDown":case"onMouseDownCapture":case"onMouseMove":case"onMouseMoveCapture":case"onMouseUp":case"onMouseUpCapture":case"onMouseEnter":(r=!r.disabled)||(e=e.type,r=!(e==="button"||e==="input"||e==="select"||e==="textarea")),e=!r;break e;default:e=!1}if(e)return null;if(n&&typeof n!=="function")throw Error(k(231,t,typeof n));return n}function nm(e,t,n,r,l,o,i,a,u){var d=Array.prototype.slice.call(arguments,3);try{t.apply(n,d)}catch(h){this.onError(h)}}function lm(e,t,n,r,l,o,i,a,u){lr=!1,Ql=null,nm.apply(rm,arguments)}function om(e,t,n,r,l,o,i,a,u){if(lm.apply(this,arguments),lr){if(lr){var d=Ql;lr=!1,Ql=null}else throw Error(k(198));Kl||(Kl=!0,Di=d)}}function Ut(e){var t=e,n=e;if(e.alternate)for(;t.return;)t=t.return;else{e=t;do t=e,(t.flags&4098)!==0&&(n=t.return),e=t.return;while(e)}return t.tag===3?n:null}function tc(e){if(e.tag===13){var t=e.memoizedState;if(t===null&&(e=e.alternate,e!==null&&(t=e.memoizedState)),t!==null)return t.dehydrated}return null}function $u(e){if(Ut(e)!==e)throw Error(k(188))}function im(e){var t=e.alternate;if(!t){if(t=Ut(e),t===null)throw Error(k(188));return t!==e?null:e}for(var n=e,r=t;;){var l=n.return;if(l===null)break;var o=l.alternate;if(o===null){if(r=l.return,r!==null){n=r;continue}break}if(l.child===o.child){for(o=l.child;o;){if(o===n)return $u(l),e;if(o===r)return $u(l),t;o=o.sibling}throw Error(k(188))}if(n.return!==r.return)n=l,r=o;else{for(var i=!1,a=l.child;a;){if(a===n){i=!0,n=l,r=o;break}if(a===r){i=!0,r=l,n=o;break}a=a.sibling}if(!i){for(a=o.child;a;){if(a===n){i=!0,n=o,r=l;break}if(a===r){i=!0,r=o,n=l;break}a=a.sibling}if(!i)throw Error(k(189))}}if(n.alternate!==r)throw Error(k(190))}if(n.tag!==3)throw Error(k(188));return n.stateNode.current===n?e:t}function nc(e){return e=im(e),e!==null?rc(e):null}function rc(e){if(e.tag===5||e.tag===6)return e;for(e=e.child;e!==null;){var t=rc(e);if(t!==null)return t;e=e.sibling}return null}function dm(e){if($e&&typeof $e.onCommitFiberRoot==="function")try{$e.onCommitFiberRoot(ho,e,void 0,(e.current.flags&128)===128)}catch(t){}}function mm(e){return e>>>=0,e===0?32:31-(fm(e)/pm|0)|0}function Jn(e){switch(e&-e){case 1:return 1;case 2:return 2;case 4:return 4;case 8:return 8;case 16:return 16;case 32:return 32;case 64:case 128:case 256:case 512:case 1024:case 2048:case 4096:case 8192:case 16384:case 32768:case 65536:case 131072:case 262144:case 524288:case 1048576:case 2097152:return e&4194240;case 4194304:case 8388608:case 16777216:case 33554432:case 67108864:return e&130023424;case 134217728:return 134217728;case 268435456:return 268435456;case 536870912:return 536870912;case 1073741824:return 1073741824;default:return e}}function Xl(e,t){var n=e.pendingLanes;if(n===0)return 0;var r=0,l=e.suspendedLanes,o=e.pingedLanes,i=n&268435455;if(i!==0){var a=i&~l;a!==0?r=Jn(a):(o&=i,o!==0&&(r=Jn(o)))}else i=n&~l,i!==0?r=Jn(i):o!==0&&(r=Jn(o));if(r===0)return 0;if(t!==0&&t!==r&&(t&l)===0&&(l=r&-r,o=t&-t,l>=o||l===16&&(o&4194240)!==0))return t;if((r&4)!==0&&(r|=n&16),t=e.entangledLanes,t!==0)for(e=e.entanglements,t&=r;0<t;)n=31-Oe(t),l=1<<n,r|=e[n],t&=~l;return r}function hm(e,t){switch(e){case 1:case 2:case 4:return t+250;case 8:case 16:case 32:case 64:case 128:case 256:case 512:case 1024:case 2048:case 4096:case 8192:case 16384:case 32768:case 65536:case 131072:case 262144:case 524288:case 1048576:case 2097152:return t+5000;case 4194304:case 8388608:case 16777216:case 33554432:case 67108864:return-1;case 134217728:case 268435456:case 536870912:case 1073741824:return-1;default:return-1}}function vm(e,t){for(var{suspendedLanes:n,pingedLanes:r,expirationTimes:l,pendingLanes:o}=e;0<o;){var i=31-Oe(o),a=1<<i,u=l[i];if(u===-1){if((a&n)===0||(a&r)!==0)l[i]=hm(a,t)}else u<=t&&(e.expiredLanes|=a);o&=~a}}function Oi(e){return e=e.pendingLanes&-1073741825,e!==0?e:e&1073741824?1073741824:0}function ac(){var e=Sl;return Sl<<=1,(Sl&4194240)===0&&(Sl=64),e}function ei(e){for(var t=[],n=0;31>n;n++)t.push(e);return t}function Tr(e,t,n){e.pendingLanes|=t,t!==536870912&&(e.suspendedLanes=0,e.pingedLanes=0),e=e.eventTimes,t=31-Oe(t),e[t]=n}function gm(e,t){var n=e.pendingLanes&~t;e.pendingLanes=t,e.suspendedLanes=0,e.pingedLanes=0,e.expiredLanes&=t,e.mutableReadLanes&=t,e.entangledLanes&=t,t=e.entanglements;var r=e.eventTimes;for(e=e.expirationTimes;0<n;){var l=31-Oe(n),o=1<<l;t[l]=0,r[l]=-1,e[l]=-1,n&=~o}}function wa(e,t){var n=e.entangledLanes|=t;for(e=e.entanglements;n;){var r=31-Oe(n),l=1<<r;l&t|e[r]&t&&(e[r]|=t),n&=~l}}function uc(e){return e&=-e,1<e?4<e?(e&268435455)!==0?16:536870912:4:1}function Hu(e,t){switch(e){case"focusin":case"focusout":dt=null;break;case"dragenter":case"dragleave":ft=null;break;case"mouseover":case"mouseout":pt=null;break;case"pointerover":case"pointerout":hr.delete(t.pointerId);break;case"gotpointercapture":case"lostpointercapture":vr.delete(t.pointerId)}}function Hn(e,t,n,r,l,o){if(e===null||e.nativeEvent!==o)return e={blockedOn:t,domEventName:n,eventSystemFlags:r,nativeEvent:o,targetContainers:[l]},t!==null&&(t=Ar(t),t!==null&&ka(t)),e;return e.eventSystemFlags|=r,t=e.targetContainers,l!==null&&t.indexOf(l)===-1&&t.push(l),e}function wm(e,t,n,r,l){switch(t){case"focusin":return dt=Hn(dt,e,t,n,r,l),!0;case"dragenter":return ft=Hn(ft,e,t,n,r,l),!0;case"mouseover":return pt=Hn(pt,e,t,n,r,l),!0;case"pointerover":var o=l.pointerId;return hr.set(o,Hn(hr.get(o)||null,e,t,n,r,l)),!0;case"gotpointercapture":return o=l.pointerId,vr.set(o,Hn(vr.get(o)||null,e,t,n,r,l)),!0}return!1}function pc(e){var t=Ot(e.target);if(t!==null){var n=Ut(t);if(n!==null){if(t=n.tag,t===13){if(t=tc(n),t!==null){e.blockedOn=t,fc(e.priority,function(){cc(n)});return}}else if(t===3&&n.stateNode.current.memoizedState.isDehydrated){e.blockedOn=n.tag===3?n.stateNode.containerInfo:null;return}}}e.blockedOn=null}function Ol(e){if(e.blockedOn!==null)return!1;for(var t=e.targetContainers;0<t.length;){var n=Fi(e.domEventName,e.eventSystemFlags,t[0],e.nativeEvent);if(n===null){n=e.nativeEvent;var r=new n.constructor(n.type,n);Ti=r,n.target.dispatchEvent(r),Ti=null}else return t=Ar(n),t!==null&&ka(t),e.blockedOn=n,!1;t.shift()}return!0}function Uu(e,t,n){Ol(e)&&n.delete(t)}function km(){Mi=!1,dt!==null&&Ol(dt)&&(dt=null),ft!==null&&Ol(ft)&&(ft=null),pt!==null&&Ol(pt)&&(pt=null),hr.forEach(Uu),vr.forEach(Uu)}function Un(e,t){e.blockedOn===t&&(e.blockedOn=null,Mi||(Mi=!0,V.unstable_scheduleCallback(V.unstable_NormalPriority,km)))}function gr(e){function t(l){return Un(l,e)}if(0<Nl.length){Un(Nl[0],e);for(var n=1;n<Nl.length;n++){var r=Nl[n];r.blockedOn===e&&(r.blockedOn=null)}}dt!==null&&Un(dt,e),ft!==null&&Un(ft,e),pt!==null&&Un(pt,e),hr.forEach(t),vr.forEach(t);for(n=0;n<at.length;n++)r=at[n],r.blockedOn===e&&(r.blockedOn=null);for(;0<at.length&&(n=at[0],n.blockedOn===null);)pc(n),n.blockedOn===null&&at.shift()}function Sm(e,t,n,r){var l=M,o=hn.transition;hn.transition=null;try{M=1,Sa(e,t,n,r)}finally{M=l,hn.transition=o}}function xm(e,t,n,r){var l=M,o=hn.transition;hn.transition=null;try{M=4,Sa(e,t,n,r)}finally{M=l,hn.transition=o}}function Sa(e,t,n,r){if(Gl){var l=Fi(e,t,n,r);if(l===null)ii(e,t,r,Zl,n),Hu(e,r);else if(wm(l,e,t,n,r))r.stopPropagation();else if(Hu(e,r),t&4&&-1<ym.indexOf(e)){for(;l!==null;){var o=Ar(l);if(o!==null&&sc(o),o=Fi(e,t,n,r),o===null&&ii(e,t,r,Zl,n),o===l)break;l=o}l!==null&&r.stopPropagation()}else ii(e,t,r,null,n)}}function Fi(e,t,n,r){if(Zl=null,e=ga(r),e=Ot(e),e!==null)if(t=Ut(e),t===null)e=null;else if(n=t.tag,n===13){if(e=tc(t),e!==null)return e;e=null}else if(n===3){if(t.stateNode.current.memoizedState.isDehydrated)return t.tag===3?t.stateNode.containerInfo:null;e=null}else t!==e&&(e=null);return Zl=e,null}function mc(e){switch(e){case"cancel":case"click":case"close":case"contextmenu":case"copy":case"cut":case"auxclick":case"dblclick":case"dragend":case"dragstart":case"drop":case"focusin":case"focusout":case"input":case"invalid":case"keydown":case"keypress":case"keyup":case"mousedown":case"mouseup":case"paste":case"pause":case"play":case"pointercancel":case"pointerdown":case"pointerup":case"ratechange":case"reset":case"resize":case"seeked":case"submit":case"touchcancel":case"touchend":case"touchstart":case"volumechange":case"change":case"selectionchange":case"textInput":case"compositionstart":case"compositionend":case"compositionupdate":case"beforeblur":case"afterblur":case"beforeinput":case"blur":case"fullscreenchange":case"focus":case"hashchange":case"popstate":case"select":case"selectstart":return 1;case"drag":case"dragenter":case"dragexit":case"dragleave":case"dragover":case"mousemove":case"mouseout":case"mouseover":case"pointermove":case"pointerout":case"pointerover":case"scroll":case"toggle":case"touchmove":case"wheel":case"mouseenter":case"mouseleave":case"pointerenter":case"pointerleave":return 4;case"message":switch(sm()){case ya:return 1;case oc:return 4;case Yl:case cm:return 16;case ic:return 536870912;default:return 16}default:return 16}}function hc(){if(Ml)return Ml;var e,t=xa,n=t.length,r,l="value"in st?st.value:st.textContent,o=l.length;for(e=0;e<n&&t[e]===l[e];e++);var i=n-e;for(r=1;r<=i&&t[n-r]===l[o-r];r++);return Ml=l.slice(e,1<r?1-r:void 0)}function Fl(e){var t=e.keyCode;return"charCode"in e?(e=e.charCode,e===0&&t===13&&(e=13)):e=t,e===10&&(e=13),32<=e||e===13?e:0}function El(){return!0}function Qu(){return!1}function ke(e){function t(n,r,l,o,i){this._reactName=n,this._targetInst=l,this.type=r,this.nativeEvent=o,this.target=i,this.currentTarget=null;for(var a in e)e.hasOwnProperty(a)&&(n=e[a],this[a]=n?n(o):o[a]);return this.isDefaultPrevented=(o.defaultPrevented!=null?o.defaultPrevented:o.returnValue===!1)?El:Qu,this.isPropagationStopped=Qu,this}return H(t.prototype,{preventDefault:function(){this.defaultPrevented=!0;var n=this.nativeEvent;n&&(n.preventDefault?n.preventDefault():typeof n.returnValue!=="unknown"&&(n.returnValue=!1),this.isDefaultPrevented=El)},stopPropagation:function(){var n=this.nativeEvent;n&&(n.stopPropagation?n.stopPropagation():typeof n.cancelBubble!=="unknown"&&(n.cancelBubble=!0),this.isPropagationStopped=El)},persist:function(){},isPersistent:El}),t}function Fm(e){var t=this.nativeEvent;return t.getModifierState?t.getModifierState(e):(e=Mm[e])?!!t[e]:!1}function Ea(){return Fm}function gc(e,t){switch(e){case"keyup":return Qm.indexOf(t.keyCode)!==-1;case"keydown":return t.keyCode!==229;case"keypress":case"mousedown":case"focusout":return!0;default:return!1}}function yc(e){return e=e.detail,typeof e==="object"&&"data"in e?e.data:null}function Ym(e,t){switch(e){case"compositionend":return yc(t);case"keypress":if(t.which!==32)return null;return Zu=!0,Gu;case"textInput":return e=t.data,e===Gu&&Zu?null:e;default:return null}}function Xm(e,t){if(tn)return e==="compositionend"||!Ca&&gc(e,t)?(e=hc(),Ml=xa=st=null,tn=!1,e):null;switch(e){case"paste":return null;case"keypress":if(!(t.ctrlKey||t.altKey||t.metaKey)||t.ctrlKey&&t.altKey){if(t.char&&1<t.char.length)return t.char;if(t.which)return String.fromCharCode(t.which)}return null;case"compositionend":return vc&&t.locale!=="ko"?null:t.data;default:return null}}function Ju(e){var t=e&&e.nodeName&&e.nodeName.toLowerCase();return t==="input"?!!Gm[e.type]:t==="textarea"?!0:!1}function wc(e,t,n,r){Zs(r),t=Jl(t,"onChange"),0<t.length&&(n=new Na("onChange","change",null,n,r),e.push({event:n,listeners:t}))}function Zm(e){Ic(e,0)}function go(e){var t=ln(e);if(Hs(t))return e}function Jm(e,t){if(e==="change")return t}function qu(){ir&&(ir.detachEvent("onpropertychange",Sc),yr=ir=null)}function Sc(e){if(e.propertyName==="value"&&go(yr)){var t=[];wc(t,yr,e,ga(e)),ec(Zm,t)}}function qm(e,t,n){e==="focusin"?(qu(),ir=t,yr=n,ir.attachEvent("onpropertychange",Sc)):e==="focusout"&&qu()}function jm(e){if(e==="selectionchange"||e==="keyup"||e==="keydown")return go(yr)}function eh(e,t){if(e==="click")return go(t)}function th(e,t){if(e==="input"||e==="change")return go(t)}function nh(e,t){return e===t&&(e!==0||1/e===1/t)||e!==e&&t!==t}function wr(e,t){if(Fe(e,t))return!0;if(typeof e!=="object"||e===null||typeof t!=="object"||t===null)return!1;var n=Object.keys(e),r=Object.keys(t);if(n.length!==r.length)return!1;for(r=0;r<n.length;r++){var l=n[r];if(!gi.call(t,l)||!Fe(e[l],t[l]))return!1}return!0}function ju(e){for(;e&&e.firstChild;)e=e.firstChild;return e}function es(e,t){var n=ju(e);e=0;for(var r;n;){if(n.nodeType===3){if(r=e+n.textContent.length,e<=t&&r>=t)return{node:n,offset:t-e};e=r}e:{for(;n;){if(n.nextSibling){n=n.nextSibling;break e}n=n.parentNode}n=void 0}n=ju(n)}}function xc(e,t){return e&&t?e===t?!0:e&&e.nodeType===3?!1:t&&t.nodeType===3?xc(e,t.parentNode):("contains"in e)?e.contains(t):e.compareDocumentPosition?!!(e.compareDocumentPosition(t)&16):!1:!1}function Nc(){for(var e=window,t=Ul();t instanceof e.HTMLIFrameElement;){try{var n=typeof t.contentWindow.location.href==="string"}catch(r){n=!1}if(n)e=t.contentWindow;else break;t=Ul(e.document)}return t}function _a(e){var t=e&&e.nodeName&&e.nodeName.toLowerCase();return t&&(t==="input"&&(e.type==="text"||e.type==="search"||e.type==="tel"||e.type==="url"||e.type==="password")||t==="textarea"||e.contentEditable==="true")}function rh(e){var t=Nc(),n=e.focusedElem,r=e.selectionRange;if(t!==n&&n&&n.ownerDocument&&xc(n.ownerDocument.documentElement,n)){if(r!==null&&_a(n)){if(t=r.start,e=r.end,e===void 0&&(e=t),"selectionStart"in n)n.selectionStart=t,n.selectionEnd=Math.min(e,n.value.length);else if(e=(t=n.ownerDocument||document)&&t.defaultView||window,e.getSelection){e=e.getSelection();var l=n.textContent.length,o=Math.min(r.start,l);r=r.end===void 0?o:Math.min(r.end,l),!e.extend&&o>r&&(l=r,r=o,o=l),l=es(n,o);var i=es(n,r);l&&i&&(e.rangeCount!==1||e.anchorNode!==l.node||e.anchorOffset!==l.offset||e.focusNode!==i.node||e.focusOffset!==i.offset)&&(t=t.createRange(),t.setStart(l.node,l.offset),e.removeAllRanges(),o>r?(e.addRange(t),e.extend(i.node,i.offset)):(t.setEnd(i.node,i.offset),e.addRange(t)))}}t=[];for(e=n;e=e.parentNode;)e.nodeType===1&&t.push({element:e,left:e.scrollLeft,top:e.scrollTop});typeof n.focus==="function"&&n.focus();for(n=0;n<t.length;n++)e=t[n],e.element.scrollLeft=e.left,e.element.scrollTop=e.top}}function ts(e,t,n){var r=n.window===n?n.document:n.nodeType===9?n:n.ownerDocument;bi||nn==null||nn!==Ul(r)||(r=nn,("selectionStart"in r)&&_a(r)?r={start:r.selectionStart,end:r.selectionEnd}:(r=(r.ownerDocument&&r.ownerDocument.defaultView||window).getSelection(),r={anchorNode:r.anchorNode,anchorOffset:r.anchorOffset,focusNode:r.focusNode,focusOffset:r.focusOffset}),ar&&wr(ar,r)||(ar=r,r=Jl(Ri,"onSelect"),0<r.length&&(t=new Na("onSelect","select",null,t,n),e.push({event:t,listeners:r}),t.target=nn)))}function Cl(e,t){var n={};return n[e.toLowerCase()]=t.toLowerCase(),n["Webkit"+e]="webkit"+t,n["Moz"+e]="moz"+t,n}function yo(e){if(li[e])return li[e];if(!rn[e])return e;var t=rn[e],n;for(n in t)if(t.hasOwnProperty(n)&&n in Ec)return li[e]=t[n];return e}function St(e,t){Tc.set(e,t),Ht(t,[e])}function rs(e,t,n){var r=e.type||"unknown-event";e.currentTarget=n,om(r,t,void 0,e),e.currentTarget=null}function Ic(e,t){t=(t&4)!==0;for(var n=0;n<e.length;n++){var r=e[n],l=r.event;r=r.listeners;e:{var o=void 0;if(t)for(var i=r.length-1;0<=i;i--){var a=r[i],u=a.instance,d=a.currentTarget;if(a=a.listener,u!==o&&l.isPropagationStopped())break e;rs(l,a,d),o=u}else for(i=0;i<r.length;i++){if(a=r[i],u=a.instance,d=a.currentTarget,a=a.listener,u!==o&&l.isPropagationStopped())break e;rs(l,a,d),o=u}}}if(Kl)throw e=Di,Kl=!1,Di=null,e}function b(e,t){var n=t[Ui];n===void 0&&(n=t[Ui]=new Set);var r=e+"__bubble";n.has(r)||(Ac(t,e,2,!1),n.add(r))}function oi(e,t,n){var r=0;t&&(r|=4),Ac(n,e,r,t)}function kr(e){if(!e[_l]){e[_l]=!0,Bs.forEach(function(n){n!=="selectionchange"&&(oh.has(n)||oi(n,!1,e),oi(n,!0,e))});var t=e.nodeType===9?e:e.ownerDocument;t===null||t[_l]||(t[_l]=!0,oi("selectionchange",!1,t))}}function Ac(e,t,n,r){switch(mc(t)){case 1:var l=Sm;break;case 4:l=xm;break;default:l=Sa}n=l.bind(null,t,n,e),l=void 0,!Ai||t!=="touchstart"&&t!=="touchmove"&&t!=="wheel"||(l=!0),r?l!==void 0?e.addEventListener(t,n,{capture:!0,passive:l}):e.addEventListener(t,n,!0):l!==void 0?e.addEventListener(t,n,{passive:l}):e.addEventListener(t,n,!1)}function ii(e,t,n,r,l){var o=r;if((t&1)===0&&(t&2)===0&&r!==null)e:for(;;){if(r===null)return;var i=r.tag;if(i===3||i===4){var a=r.stateNode.containerInfo;if(a===l||a.nodeType===8&&a.parentNode===l)break;if(i===4)for(i=r.return;i!==null;){var u=i.tag;if(u===3||u===4){if(u=i.stateNode.containerInfo,u===l||u.nodeType===8&&u.parentNode===l)return}i=i.return}for(;a!==null;){if(i=Ot(a),i===null)return;if(u=i.tag,u===5||u===6){r=o=i;continue e}a=a.parentNode}}r=r.return}ec(function(){var d=o,h=ga(n),w=[];e:{var v=Tc.get(e);if(v!==void 0){var x=Na,N=e;switch(e){case"keypress":if(Fl(n)===0)break e;case"keydown":case"keyup":x=bm;break;case"focusin":N="focus",x=ri;break;case"focusout":N="blur",x=ri;break;case"beforeblur":case"afterblur":x=ri;break;case"click":if(n.button===2)break e;case"auxclick":case"dblclick":case"mousedown":case"mousemove":case"mouseup":case"mouseout":case"mouseover":case"contextmenu":x=Ku;break;case"drag":case"dragend":case"dragenter":case"dragexit":case"dragleave":case"dragover":case"dragstart":case"drop":x=Cm;break;case"touchcancel":case"touchend":case"touchmove":case"touchstart":x=Vm;break;case Cc:case _c:case Pc:x=zm;break;case zc:x=Wm;break;case"scroll":x=Nm;break;case"wheel":x=Um;break;case"copy":case"cut":case"paste":x=Im;break;case"gotpointercapture":case"lostpointercapture":case"pointercancel":case"pointerdown":case"pointermove":case"pointerout":case"pointerover":case"pointerup":x=Xu}var _=(t&4)!==0,R=!_&&e==="scroll",f=_?v!==null?v+"Capture":null:v;_=[];for(var s=d,p;s!==null;){p=s;var g=p.stateNode;if(p.tag===5&&g!==null&&(p=g,f!==null&&(g=mr(s,f),g!=null&&_.push(Sr(s,g,p)))),R)break;s=s.return}0<_.length&&(v=new x(v,N,null,n,h),w.push({event:v,listeners:_}))}}if((t&7)===0){e:{if(v=e==="mouseover"||e==="pointerover",x=e==="mouseout"||e==="pointerout",v&&n!==Ti&&(N=n.relatedTarget||n.fromElement)&&(Ot(N)||N[Je]))break e;if(x||v){if(v=h.window===h?h:(v=h.ownerDocument)?v.defaultView||v.parentWindow:window,x){if(N=n.relatedTarget||n.toElement,x=d,N=N?Ot(N):null,N!==null&&(R=Ut(N),N!==R||N.tag!==5&&N.tag!==6))N=null}else x=null,N=d;if(x!==N){if(_=Ku,g="onMouseLeave",f="onMouseEnter",s="mouse",e==="pointerout"||e==="pointerover")_=Xu,g="onPointerLeave",f="onPointerEnter",s="pointer";if(R=x==null?v:ln(x),p=N==null?v:ln(N),v=new _(g,s+"leave",x,n,h),v.target=R,v.relatedTarget=p,g=null,Ot(h)===d&&(_=new _(f,s+"enter",N,n,h),_.target=p,_.relatedTarget=R,g=_),R=g,x&&N)t:{_=x,f=N,s=0;for(p=_;p;p=Jt(p))s++;p=0;for(g=f;g;g=Jt(g))p++;for(;0<s-p;)_=Jt(_),s--;for(;0<p-s;)f=Jt(f),p--;for(;s--;){if(_===f||f!==null&&_===f.alternate)break t;_=Jt(_),f=Jt(f)}_=null}else _=null;x!==null&&ls(w,v,x,_,!1),N!==null&&R!==null&&ls(w,R,N,_,!0)}}}e:{if(v=d?ln(d):window,x=v.nodeName&&v.nodeName.toLowerCase(),x==="select"||x==="input"&&v.type==="file")var E=Jm;else if(Ju(v))if(kc)E=th;else{E=jm;var P=qm}else(x=v.nodeName)&&x.toLowerCase()==="input"&&(v.type==="checkbox"||v.type==="radio")&&(E=eh);if(E&&(E=E(e,d))){wc(w,E,n,h);break e}P&&P(e,v,d),e==="focusout"&&(P=v._wrapperState)&&P.controlled&&v.type==="number"&&Ei(v,"number",v.value)}switch(P=d?ln(d):window,e){case"focusin":if(Ju(P)||P.contentEditable==="true")nn=P,Ri=d,ar=null;break;case"focusout":ar=Ri=nn=null;break;case"mousedown":bi=!0;break;case"contextmenu":case"mouseup":case"dragend":bi=!1,ts(w,n,h);break;case"selectionchange":if(lh)break;case"keydown":case"keyup":ts(w,n,h)}var z;if(Ca)e:{switch(e){case"compositionstart":var T="onCompositionStart";break e;case"compositionend":T="onCompositionEnd";break e;case"compositionupdate":T="onCompositionUpdate";break e}T=void 0}else tn?gc(e,n)&&(T="onCompositionEnd"):e==="keydown"&&n.keyCode===229&&(T="onCompositionStart");if(T&&(vc&&n.locale!=="ko"&&(tn||T!=="onCompositionStart"?T==="onCompositionEnd"&&tn&&(z=hc()):(st=h,xa=("value"in st)?st.value:st.textContent,tn=!0)),P=Jl(d,T),0<P.length&&(T=new Yu(T,e,null,n,h),w.push({event:T,listeners:P}),z?T.data=z:(z=yc(n),z!==null&&(T.data=z)))),z=Km?Ym(e,n):Xm(e,n))d=Jl(d,"onBeforeInput"),0<d.length&&(h=new Yu("onBeforeInput","beforeinput",null,n,h),w.push({event:h,listeners:d}),h.data=z)}Ic(w,t)})}function Sr(e,t,n){return{instance:e,listener:t,currentTarget:n}}function Jl(e,t){for(var n=t+"Capture",r=[];e!==null;){var l=e,o=l.stateNode;l.tag===5&&o!==null&&(l=o,o=mr(e,n),o!=null&&r.unshift(Sr(e,o,l)),o=mr(e,t),o!=null&&r.push(Sr(e,o,l))),e=e.return}return r}function Jt(e){if(e===null)return null;do e=e.return;while(e&&e.tag!==5);return e?e:null}function ls(e,t,n,r,l){for(var o=t._reactName,i=[];n!==null&&n!==r;){var a=n,u=a.alternate,d=a.stateNode;if(u!==null&&u===r)break;a.tag===5&&d!==null&&(a=d,l?(u=mr(n,o),u!=null&&i.unshift(Sr(n,u,a))):l||(u=mr(n,o),u!=null&&i.push(Sr(n,u,a)))),n=n.return}i.length!==0&&e.push({event:t,listeners:i})}function os(e){return(typeof e==="string"?e:""+e).replace(ih,`
`).replace(ah,"")}function Pl(e,t,n){if(t=os(t),os(e)!==t&&n)throw Error(k(425))}function ql(){}function Wi(e,t){return e==="textarea"||e==="noscript"||typeof t.children==="string"||typeof t.children==="number"||typeof t.dangerouslySetInnerHTML==="object"&&t.dangerouslySetInnerHTML!==null&&t.dangerouslySetInnerHTML.__html!=null}function ch(e){setTimeout(function(){throw e})}function ai(e,t){var n=t,r=0;do{var l=n.nextSibling;if(e.removeChild(n),l&&l.nodeType===8)if(n=l.data,n==="/$"){if(r===0){e.removeChild(l),gr(t);return}r--}else n!=="$"&&n!=="$?"&&n!=="$!"||r++;n=l}while(n);gr(t)}function mt(e){for(;e!=null;e=e.nextSibling){var t=e.nodeType;if(t===1||t===3)break;if(t===8){if(t=e.data,t==="$"||t==="$!"||t==="$?")break;if(t==="/$")return null}}return e}function as(e){e=e.previousSibling;for(var t=0;e;){if(e.nodeType===8){var n=e.data;if(n==="$"||n==="$!"||n==="$?"){if(t===0)return e;t--}else n==="/$"&&t++}e=e.previousSibling}return null}function Ot(e){var t=e[Ve];if(t)return t;for(var n=e.parentNode;n;){if(t=n[Je]||n[Ve]){if(n=t.alternate,t.child!==null||n!==null&&n.child!==null)for(e=as(e);e!==null;){if(n=e[Ve])return n;e=as(e)}return t}e=n,n=e.parentNode}return null}function Ar(e){return e=e[Ve]||e[Je],!e||e.tag!==5&&e.tag!==6&&e.tag!==13&&e.tag!==3?null:e}function ln(e){if(e.tag===5||e.tag===6)return e.stateNode;throw Error(k(33))}function wo(e){return e[xr]||null}function xt(e){return{current:e}}function B(e){0>on||(e.current=Qi[on],Qi[on]=null,on--)}function F(e,t){on++,Qi[on]=e.current,e.current=t}function wn(e,t){var n=e.type.contextTypes;if(!n)return kt;var r=e.stateNode;if(r&&r.__reactInternalMemoizedUnmaskedChildContext===t)return r.__reactInternalMemoizedMaskedChildContext;var l={},o;for(o in n)l[o]=t[o];return r&&(e=e.stateNode,e.__reactInternalMemoizedUnmaskedChildContext=t,e.__reactInternalMemoizedMaskedChildContext=l),l}function pe(e){return e=e.childContextTypes,e!==null&&e!==void 0}function jl(){B(fe),B(oe)}function us(e,t,n){if(oe.current!==kt)throw Error(k(168));F(oe,t),F(fe,n)}function Dc(e,t,n){var r=e.stateNode;if(t=t.childContextTypes,typeof r.getChildContext!=="function")return n;r=r.getChildContext();for(var l in r)if(!(l in t))throw Error(k(108,qp(e)||"Unknown",l));return H({},n,r)}function eo(e){return e=(e=e.stateNode)&&e.__reactInternalMemoizedMergedChildContext||kt,Bt=oe.current,F(oe,e),F(fe,fe.current),!0}function ss(e,t,n){var r=e.stateNode;if(!r)throw Error(k(169));n?(e=Dc(e,t,Bt),r.__reactInternalMemoizedMergedChildContext=e,B(fe),B(oe),F(oe,e)):B(fe),F(fe,n)}function Oc(e){Ke===null?Ke=[e]:Ke.push(e)}function ph(e){ko=!0,Oc(e)}function Nt(){if(!ui&&Ke!==null){ui=!0;var e=0,t=M;try{var n=Ke;for(M=1;e<n.length;e++){var r=n[e];do r=r(!0);while(r!==null)}Ke=null,ko=!1}catch(l){throw Ke!==null&&(Ke=Ke.slice(e+1)),lc(ya,Nt),l}finally{M=t,ui=!1}}return null}function At(e,t){an[un++]=no,an[un++]=to,to=e,no=t}function Mc(e,t,n){xe[Ne++]=Ye,xe[Ne++]=Xe,xe[Ne++]=Lt,Lt=e;var r=Ye;e=Xe;var l=32-Oe(r)-1;r&=~(1<<l),n+=1;var o=32-Oe(t)+l;if(30<o){var i=l-l%5;o=(r&(1<<i)-1).toString(32),r>>=i,l-=i,Ye=1<<32-Oe(t)+l|n<<l|r,Xe=o+e}else Ye=1<<o|n<<l|r,Xe=e}function Pa(e){e.return!==null&&(At(e,1),Mc(e,1,0))}function za(e){for(;e===to;)to=an[--un],an[un]=null,no=an[--un],an[un]=null;for(;e===Lt;)Lt=xe[--Ne],xe[Ne]=null,Xe=xe[--Ne],xe[Ne]=null,Ye=xe[--Ne],xe[Ne]=null}function Fc(e,t){var n=Ee(5,null,null,0);n.elementType="DELETED",n.stateNode=t,n.return=e,t=e.deletions,t===null?(e.deletions=[n],e.flags|=16):t.push(n)}function cs(e,t){switch(e.tag){case 5:var n=e.type;return t=t.nodeType!==1||n.toLowerCase()!==t.nodeName.toLowerCase()?null:t,t!==null?(e.stateNode=t,we=e,ye=mt(t.firstChild),!0):!1;case 6:return t=e.pendingProps===""||t.nodeType!==3?null:t,t!==null?(e.stateNode=t,we=e,ye=null,!0):!1;case 13:return t=t.nodeType!==8?null:t,t!==null?(n=Lt!==null?{id:Ye,overflow:Xe}:null,e.memoizedState={dehydrated:t,treeContext:n,retryLane:1073741824},n=Ee(18,null,null,0),n.stateNode=t,n.return=e,e.child=n,we=e,ye=null,!0):!1;default:return!1}}function Ki(e){return(e.mode&1)!==0&&(e.flags&128)===0}function Yi(e){if(L){var t=ye;if(t){var n=t;if(!cs(e,t)){if(Ki(e))throw Error(k(418));t=mt(n.nextSibling);var r=we;t&&cs(e,t)?Fc(r,n):(e.flags=e.flags&-4097|2,L=!1,we=e)}}else{if(Ki(e))throw Error(k(418));e.flags=e.flags&-4097|2,L=!1,we=e}}}function ds(e){for(e=e.return;e!==null&&e.tag!==5&&e.tag!==3&&e.tag!==13;)e=e.return;we=e}function zl(e){if(e!==we)return!1;if(!L)return ds(e),L=!0,!1;var t;if((t=e.tag!==3)&&!(t=e.tag!==5)&&(t=e.type,t=t!=="head"&&t!=="body"&&!Wi(e.type,e.memoizedProps)),t&&(t=ye)){if(Ki(e))throw Rc(),Error(k(418));for(;t;)Fc(e,t),t=mt(t.nextSibling)}if(ds(e),e.tag===13){if(e=e.memoizedState,e=e!==null?e.dehydrated:null,!e)throw Error(k(317));e:{e=e.nextSibling;for(t=0;e;){if(e.nodeType===8){var n=e.data;if(n==="/$"){if(t===0){ye=mt(e.nextSibling);break e}t--}else n!=="$"&&n!=="$!"&&n!=="$?"||t++}e=e.nextSibling}ye=null}}else ye=we?mt(e.stateNode.nextSibling):null;return!0}function Rc(){for(var e=ye;e;)e=mt(e.nextSibling)}function kn(){ye=we=null,L=!1}function Ta(e){De===null?De=[e]:De.push(e)}function Kn(e,t,n){if(e=n.ref,e!==null&&typeof e!=="function"&&typeof e!=="object"){if(n._owner){if(n=n._owner,n){if(n.tag!==1)throw Error(k(309));var r=n.stateNode}if(!r)throw Error(k(147,e));var l=r,o=""+e;if(t!==null&&t.ref!==null&&typeof t.ref==="function"&&t.ref._stringRef===o)return t.ref;return t=function(i){var a=l.refs;i===null?delete a[o]:a[o]=i},t._stringRef=o,t}if(typeof e!=="string")throw Error(k(284));if(!n._owner)throw Error(k(290,e))}return e}function Tl(e,t){throw e=Object.prototype.toString.call(t),Error(k(31,e==="[object Object]"?"object with keys {"+Object.keys(t).join(", ")+"}":e))}function fs(e){var t=e._init;return t(e._payload)}function bc(e){function t(f,s){if(e){var p=f.deletions;p===null?(f.deletions=[s],f.flags|=16):p.push(s)}}function n(f,s){if(!e)return null;for(;s!==null;)t(f,s),s=s.sibling;return null}function r(f,s){for(f=new Map;s!==null;)s.key!==null?f.set(s.key,s):f.set(s.index,s),s=s.sibling;return f}function l(f,s){return f=yt(f,s),f.index=0,f.sibling=null,f}function o(f,s,p){if(f.index=p,!e)return f.flags|=1048576,s;if(p=f.alternate,p!==null)return p=p.index,p<s?(f.flags|=2,s):p;return f.flags|=2,s}function i(f){return e&&f.alternate===null&&(f.flags|=2),f}function a(f,s,p,g){if(s===null||s.tag!==6)return s=hi(p,f.mode,g),s.return=f,s;return s=l(s,p),s.return=f,s}function u(f,s,p,g){var E=p.type;if(E===en)return h(f,s,p.props.children,g,p.key);if(s!==null&&(s.elementType===E||typeof E==="object"&&E!==null&&E.$$typeof===ot&&fs(E)===s.type))return g=l(s,p.props),g.ref=Kn(f,s,p),g.return=f,g;return g=Hl(p.type,p.key,p.props,null,f.mode,g),g.ref=Kn(f,s,p),g.return=f,g}function d(f,s,p,g){if(s===null||s.tag!==4||s.stateNode.containerInfo!==p.containerInfo||s.stateNode.implementation!==p.implementation)return s=vi(p,f.mode,g),s.return=f,s;return s=l(s,p.children||[]),s.return=f,s}function h(f,s,p,g,E){if(s===null||s.tag!==7)return s=bt(p,f.mode,g,E),s.return=f,s;return s=l(s,p),s.return=f,s}function w(f,s,p){if(typeof s==="string"&&s!==""||typeof s==="number")return s=hi(""+s,f.mode,p),s.return=f,s;if(typeof s==="object"&&s!==null){switch(s.$$typeof){case yl:return p=Hl(s.type,s.key,s.props,null,f.mode,p),p.ref=Kn(f,null,s),p.return=f,p;case jt:return s=vi(s,f.mode,p),s.return=f,s;case ot:var g=s._init;return w(f,g(s._payload),p)}if(Zn(s)||Wn(s))return s=bt(s,f.mode,p,null),s.return=f,s;Tl(f,s)}return null}function v(f,s,p,g){var E=s!==null?s.key:null;if(typeof p==="string"&&p!==""||typeof p==="number")return E!==null?null:a(f,s,""+p,g);if(typeof p==="object"&&p!==null){switch(p.$$typeof){case yl:return p.key===E?u(f,s,p,g):null;case jt:return p.key===E?d(f,s,p,g):null;case ot:return E=p._init,v(f,s,E(p._payload),g)}if(Zn(p)||Wn(p))return E!==null?null:h(f,s,p,g,null);Tl(f,p)}return null}function x(f,s,p,g,E){if(typeof g==="string"&&g!==""||typeof g==="number")return f=f.get(p)||null,a(s,f,""+g,E);if(typeof g==="object"&&g!==null){switch(g.$$typeof){case yl:return f=f.get(g.key===null?p:g.key)||null,u(s,f,g,E);case jt:return f=f.get(g.key===null?p:g.key)||null,d(s,f,g,E);case ot:var P=g._init;return x(f,s,p,P(g._payload),E)}if(Zn(g)||Wn(g))return f=f.get(p)||null,h(s,f,g,E,null);Tl(s,g)}return null}function N(f,s,p,g){for(var E=null,P=null,z=s,T=s=0,Q=null;z!==null&&T<p.length;T++){z.index>T?(Q=z,z=null):Q=z.sibling;var A=v(f,z,p[T],g);if(A===null){z===null&&(z=Q);break}e&&z&&A.alternate===null&&t(f,z),s=o(A,s,T),P===null?E=A:P.sibling=A,P=A,z=Q}if(T===p.length)return n(f,z),L&&At(f,T),E;if(z===null){for(;T<p.length;T++)z=w(f,p[T],g),z!==null&&(s=o(z,s,T),P===null?E=z:P.sibling=z,P=z);return L&&At(f,T),E}for(z=r(f,z);T<p.length;T++)Q=x(z,f,T,p[T],g),Q!==null&&(e&&Q.alternate!==null&&z.delete(Q.key===null?T:Q.key),s=o(Q,s,T),P===null?E=Q:P.sibling=Q,P=Q);return e&&z.forEach(function(he){return t(f,he)}),L&&At(f,T),E}function _(f,s,p,g){var E=Wn(p);if(typeof E!=="function")throw Error(k(150));if(p=E.call(p),p==null)throw Error(k(151));for(var P=E=null,z=s,T=s=0,Q=null,A=p.next();z!==null&&!A.done;T++,A=p.next()){z.index>T?(Q=z,z=null):Q=z.sibling;var he=v(f,z,A.value,g);if(he===null){z===null&&(z=Q);break}e&&z&&he.alternate===null&&t(f,z),s=o(he,s,T),P===null?E=he:P.sibling=he,P=he,z=Q}if(A.done)return n(f,z),L&&At(f,T),E;if(z===null){for(;!A.done;T++,A=p.next())A=w(f,A.value,g),A!==null&&(s=o(A,s,T),P===null?E=A:P.sibling=A,P=A);return L&&At(f,T),E}for(z=r(f,z);!A.done;T++,A=p.next())A=x(z,f,T,A.value,g),A!==null&&(e&&A.alternate!==null&&z.delete(A.key===null?T:A.key),s=o(A,s,T),P===null?E=A:P.sibling=A,P=A);return e&&z.forEach(function(Rn){return t(f,Rn)}),L&&At(f,T),E}function R(f,s,p,g){if(typeof p==="object"&&p!==null&&p.type===en&&p.key===null&&(p=p.props.children),typeof p==="object"&&p!==null){switch(p.$$typeof){case yl:e:{for(var E=p.key,P=s;P!==null;){if(P.key===E){if(E=p.type,E===en){if(P.tag===7){n(f,P.sibling),s=l(P,p.props.children),s.return=f,f=s;break e}}else if(P.elementType===E||typeof E==="object"&&E!==null&&E.$$typeof===ot&&fs(E)===P.type){n(f,P.sibling),s=l(P,p.props),s.ref=Kn(f,P,p),s.return=f,f=s;break e}n(f,P);break}else t(f,P);P=P.sibling}p.type===en?(s=bt(p.props.children,f.mode,g,p.key),s.return=f,f=s):(g=Hl(p.type,p.key,p.props,null,f.mode,g),g.ref=Kn(f,s,p),g.return=f,f=g)}return i(f);case jt:e:{for(P=p.key;s!==null;){if(s.key===P)if(s.tag===4&&s.stateNode.containerInfo===p.containerInfo&&s.stateNode.implementation===p.implementation){n(f,s.sibling),s=l(s,p.children||[]),s.return=f,f=s;break e}else{n(f,s);break}else t(f,s);s=s.sibling}s=vi(p,f.mode,g),s.return=f,f=s}return i(f);case ot:return P=p._init,R(f,s,P(p._payload),g)}if(Zn(p))return N(f,s,p,g);if(Wn(p))return _(f,s,p,g);Tl(f,p)}return typeof p==="string"&&p!==""||typeof p==="number"?(p=""+p,s!==null&&s.tag===6?(n(f,s.sibling),s=l(s,p),s.return=f,f=s):(n(f,s),s=hi(p,f.mode,g),s.return=f,f=s),i(f)):n(f,s)}return R}function Aa(){Ia=sn=lo=null}function Da(e){var t=ro.current;B(ro),e._currentValue=t}function Xi(e,t,n){for(;e!==null;){var r=e.alternate;if((e.childLanes&t)!==t?(e.childLanes|=t,r!==null&&(r.childLanes|=t)):r!==null&&(r.childLanes&t)!==t&&(r.childLanes|=t),e===n)break;e=e.return}}function vn(e,t){lo=e,Ia=sn=null,e=e.dependencies,e!==null&&e.firstContext!==null&&((e.lanes&t)!==0&&(de=!0),e.firstContext=null)}function _e(e){var t=e._currentValue;if(Ia!==e)if(e={context:e,memoizedValue:t,next:null},sn===null){if(lo===null)throw Error(k(308));sn=e,lo.dependencies={lanes:0,firstContext:e}}else sn=sn.next=e;return t}function Oa(e){Mt===null?Mt=[e]:Mt.push(e)}function Lc(e,t,n,r){var l=t.interleaved;return l===null?(n.next=n,Oa(t)):(n.next=l.next,l.next=n),t.interleaved=n,qe(e,r)}function qe(e,t){e.lanes|=t;var n=e.alternate;n!==null&&(n.lanes|=t),n=e;for(e=e.return;e!==null;)e.childLanes|=t,n=e.alternate,n!==null&&(n.childLanes|=t),n=e,e=e.return;return n.tag===3?n.stateNode:null}function Ma(e){e.updateQueue={baseState:e.memoizedState,firstBaseUpdate:null,lastBaseUpdate:null,shared:{pending:null,interleaved:null,lanes:0},effects:null}}function Vc(e,t){e=e.updateQueue,t.updateQueue===e&&(t.updateQueue={baseState:e.baseState,firstBaseUpdate:e.firstBaseUpdate,lastBaseUpdate:e.lastBaseUpdate,shared:e.shared,effects:e.effects})}function Ge(e,t){return{eventTime:e,lane:t,tag:0,payload:null,callback:null,next:null}}function ht(e,t,n){var r=e.updateQueue;if(r===null)return null;if(r=r.shared,(O&2)!==0){var l=r.pending;return l===null?t.next=t:(t.next=l.next,l.next=t),r.pending=t,qe(e,n)}return l=r.interleaved,l===null?(t.next=t,Oa(r)):(t.next=l.next,l.next=t),r.interleaved=t,qe(e,n)}function bl(e,t,n){if(t=t.updateQueue,t!==null&&(t=t.shared,(n&4194240)!==0)){var r=t.lanes;r&=e.pendingLanes,n|=r,t.lanes=n,wa(e,n)}}function ps(e,t){var{updateQueue:n,alternate:r}=e;if(r!==null&&(r=r.updateQueue,n===r)){var l=null,o=null;if(n=n.firstBaseUpdate,n!==null){do{var i={eventTime:n.eventTime,lane:n.lane,tag:n.tag,payload:n.payload,callback:n.callback,next:null};o===null?l=o=i:o=o.next=i,n=n.next}while(n!==null);o===null?l=o=t:o=o.next=t}else l=o=t;n={baseState:r.baseState,firstBaseUpdate:l,lastBaseUpdate:o,shared:r.shared,effects:r.effects},e.updateQueue=n;return}e=n.lastBaseUpdate,e===null?n.firstBaseUpdate=t:e.next=t,n.lastBaseUpdate=t}function oo(e,t,n,r){var l=e.updateQueue;it=!1;var{firstBaseUpdate:o,lastBaseUpdate:i}=l,a=l.shared.pending;if(a!==null){l.shared.pending=null;var u=a,d=u.next;u.next=null,i===null?o=d:i.next=d,i=u;var h=e.alternate;h!==null&&(h=h.updateQueue,a=h.lastBaseUpdate,a!==i&&(a===null?h.firstBaseUpdate=d:a.next=d,h.lastBaseUpdate=u))}if(o!==null){var w=l.baseState;i=0,h=d=u=null,a=o;do{var{lane:v,eventTime:x}=a;if((r&v)===v){h!==null&&(h=h.next={eventTime:x,lane:0,tag:a.tag,payload:a.payload,callback:a.callback,next:null});e:{var N=e,_=a;switch(v=t,x=n,_.tag){case 1:if(N=_.payload,typeof N==="function"){w=N.call(x,w,v);break e}w=N;break e;case 3:N.flags=N.flags&-65537|128;case 0:if(N=_.payload,v=typeof N==="function"?N.call(x,w,v):N,v===null||v===void 0)break e;w=H({},w,v);break e;case 2:it=!0}}a.callback!==null&&a.lane!==0&&(e.flags|=64,v=l.effects,v===null?l.effects=[a]:v.push(a))}else x={eventTime:x,lane:v,tag:a.tag,payload:a.payload,callback:a.callback,next:null},h===null?(d=h=x,u=w):h=h.next=x,i|=v;if(a=a.next,a===null)if(a=l.shared.pending,a===null)break;else v=a,a=v.next,v.next=null,l.lastBaseUpdate=v,l.shared.pending=null}while(1);if(h===null&&(u=w),l.baseState=u,l.firstBaseUpdate=d,l.lastBaseUpdate=h,t=l.shared.interleaved,t!==null){l=t;do i|=l.lane,l=l.next;while(l!==t)}else o===null&&(l.shared.lanes=0);$t|=i,e.lanes=i,e.memoizedState=w}}function ms(e,t,n){if(e=t.effects,t.effects=null,e!==null)for(t=0;t<e.length;t++){var r=e[t],l=r.callback;if(l!==null){if(r.callback=null,r=n,typeof l!=="function")throw Error(k(191,l));l.call(r)}}}function Ft(e){if(e===Dr)throw Error(k(174));return e}function Fa(e,t){switch(F(Er,t),F(Nr,e),F(We,Dr),e=t.nodeType,e){case 9:case 11:t=(t=t.documentElement)?t.namespaceURI:_i(null,"");break;default:e=e===8?t.parentNode:t,t=e.namespaceURI||null,e=e.tagName,t=_i(t,e)}B(We),F(We,t)}function xn(){B(We),B(Nr),B(Er)}function $c(e){Ft(Er.current);var t=Ft(We.current),n=_i(t,e.type);t!==n&&(F(Nr,e),F(We,n))}function Ra(e){Nr.current===e&&(B(We),B(Nr))}function io(e){for(var t=e;t!==null;){if(t.tag===13){var n=t.memoizedState;if(n!==null&&(n=n.dehydrated,n===null||n.data==="$?"||n.data==="$!"))return t}else if(t.tag===19&&t.memoizedProps.revealOrder!==void 0){if((t.flags&128)!==0)return t}else if(t.child!==null){t.child.return=t,t=t.child;continue}if(t===e)break;for(;t.sibling===null;){if(t.return===null||t.return===e)return null;t=t.return}t.sibling.return=t.return,t=t.sibling}return null}function ba(){for(var e=0;e<si.length;e++)si[e]._workInProgressVersionPrimary=null;si.length=0}function ne(){throw Error(k(321))}function Ba(e,t){if(t===null)return!1;for(var n=0;n<t.length&&n<e.length;n++)if(!Fe(e[n],t[n]))return!1;return!0}function La(e,t,n,r,l,o){if(Vt=o,W=t,t.memoizedState=null,t.updateQueue=null,t.lanes=0,Bl.current=e===null||e.memoizedState===null?wh:kh,e=n(r,l),ur){o=0;do{if(ur=!1,Cr=0,25<=o)throw Error(k(301));o+=1,Z=X=null,t.updateQueue=null,Bl.current=Sh,e=n(r,l)}while(ur)}if(Bl.current=uo,t=X!==null&&X.next!==null,Vt=0,Z=X=W=null,ao=!1,t)throw Error(k(300));return e}function Va(){var e=Cr!==0;return Cr=0,e}function Le(){var e={memoizedState:null,baseState:null,baseQueue:null,queue:null,next:null};return Z===null?W.memoizedState=Z=e:Z=Z.next=e,Z}function Pe(){if(X===null){var e=W.alternate;e=e!==null?e.memoizedState:null}else e=X.next;var t=Z===null?W.memoizedState:Z.next;if(t!==null)Z=t,X=e;else{if(e===null)throw Error(k(310));X=e,e={memoizedState:X.memoizedState,baseState:X.baseState,baseQueue:X.baseQueue,queue:X.queue,next:null},Z===null?W.memoizedState=Z=e:Z=Z.next=e}return Z}function _r(e,t){return typeof t==="function"?t(e):t}function di(e){var t=Pe(),n=t.queue;if(n===null)throw Error(k(311));n.lastRenderedReducer=e;var r=X,l=r.baseQueue,o=n.pending;if(o!==null){if(l!==null){var i=l.next;l.next=o.next,o.next=i}r.baseQueue=l=o,n.pending=null}if(l!==null){o=l.next,r=r.baseState;var a=i=null,u=null,d=o;do{var h=d.lane;if((Vt&h)===h)u!==null&&(u=u.next={lane:0,action:d.action,hasEagerState:d.hasEagerState,eagerState:d.eagerState,next:null}),r=d.hasEagerState?d.eagerState:e(r,d.action);else{var w={lane:h,action:d.action,hasEagerState:d.hasEagerState,eagerState:d.eagerState,next:null};u===null?(a=u=w,i=r):u=u.next=w,W.lanes|=h,$t|=h}d=d.next}while(d!==null&&d!==o);u===null?i=r:u.next=a,Fe(r,t.memoizedState)||(de=!0),t.memoizedState=r,t.baseState=i,t.baseQueue=u,n.lastRenderedState=r}if(e=n.interleaved,e!==null){l=e;do o=l.lane,W.lanes|=o,$t|=o,l=l.next;while(l!==e)}else l===null&&(n.lanes=0);return[t.memoizedState,n.dispatch]}function fi(e){var t=Pe(),n=t.queue;if(n===null)throw Error(k(311));n.lastRenderedReducer=e;var{dispatch:r,pending:l}=n,o=t.memoizedState;if(l!==null){n.pending=null;var i=l=l.next;do o=e(o,i.action),i=i.next;while(i!==l);Fe(o,t.memoizedState)||(de=!0),t.memoizedState=o,t.baseQueue===null&&(t.baseState=o),n.lastRenderedState=o}return[o,r]}function Wc(){}function Hc(e,t){var n=W,r=Pe(),l=t(),o=!Fe(r.memoizedState,l);if(o&&(r.memoizedState=l,de=!0),r=r.queue,$a(Kc.bind(null,n,r,e),[e]),r.getSnapshot!==t||o||Z!==null&&Z.memoizedState.tag&1){if(n.flags|=2048,Pr(9,Qc.bind(null,n,r,l,t),void 0,null),J===null)throw Error(k(349));(Vt&30)!==0||Uc(n,t,l)}return l}function Uc(e,t,n){e.flags|=16384,e={getSnapshot:t,value:n},t=W.updateQueue,t===null?(t={lastEffect:null,stores:null},W.updateQueue=t,t.stores=[e]):(n=t.stores,n===null?t.stores=[e]:n.push(e))}function Qc(e,t,n,r){t.value=n,t.getSnapshot=r,Yc(t)&&Xc(e)}function Kc(e,t,n){return n(function(){Yc(t)&&Xc(e)})}function Yc(e){var t=e.getSnapshot;e=e.value;try{var n=t();return!Fe(e,n)}catch(r){return!0}}function Xc(e){var t=qe(e,1);t!==null&&Me(t,e,1,-1)}function hs(e){var t=Le();return typeof e==="function"&&(e=e()),t.memoizedState=t.baseState=e,e={pending:null,interleaved:null,lanes:0,dispatch:null,lastRenderedReducer:_r,lastRenderedState:e},t.queue=e,e=e.dispatch=yh.bind(null,W,e),[t.memoizedState,e]}function Pr(e,t,n,r){return e={tag:e,create:t,destroy:n,deps:r,next:null},t=W.updateQueue,t===null?(t={lastEffect:null,stores:null},W.updateQueue=t,t.lastEffect=e.next=e):(n=t.lastEffect,n===null?t.lastEffect=e.next=e:(r=n.next,n.next=e,e.next=r,t.lastEffect=e)),e}function Gc(){return Pe().memoizedState}function Ll(e,t,n,r){var l=Le();W.flags|=e,l.memoizedState=Pr(1|t,n,void 0,r===void 0?null:r)}function So(e,t,n,r){var l=Pe();r=r===void 0?null:r;var o=void 0;if(X!==null){var i=X.memoizedState;if(o=i.destroy,r!==null&&Ba(r,i.deps)){l.memoizedState=Pr(t,n,o,r);return}}W.flags|=e,l.memoizedState=Pr(1|t,n,o,r)}function vs(e,t){return Ll(8390656,8,e,t)}function $a(e,t){return So(2048,8,e,t)}function Zc(e,t){return So(4,2,e,t)}function Jc(e,t){return So(4,4,e,t)}function qc(e,t){if(typeof t==="function")return e=e(),t(e),function(){t(null)};if(t!==null&&t!==void 0)return e=e(),t.current=e,function(){t.current=null}}function jc(e,t,n){return n=n!==null&&n!==void 0?n.concat([e]):null,So(4,4,qc.bind(null,t,e),n)}function Wa(){}function ed(e,t){var n=Pe();t=t===void 0?null:t;var r=n.memoizedState;if(r!==null&&t!==null&&Ba(t,r[1]))return r[0];return n.memoizedState=[e,t],e}function td(e,t){var n=Pe();t=t===void 0?null:t;var r=n.memoizedState;if(r!==null&&t!==null&&Ba(t,r[1]))return r[0];return e=e(),n.memoizedState=[e,t],e}function nd(e,t,n){if((Vt&21)===0)return e.baseState&&(e.baseState=!1,de=!0),e.memoizedState=n;return Fe(n,t)||(n=ac(),W.lanes|=n,$t|=n,e.baseState=!0),t}function vh(e,t){var n=M;M=n!==0&&4>n?n:4,e(!0);var r=ci.transition;ci.transition={};try{e(!1),t()}finally{M=n,ci.transition=r}}function rd(){return Pe().memoizedState}function gh(e,t,n){var r=gt(e);if(n={lane:r,action:n,hasEagerState:!1,eagerState:null,next:null},ld(e))od(t,n);else if(n=Lc(e,t,n,r),n!==null){var l=ue();Me(n,e,r,l),id(n,t,r)}}function yh(e,t,n){var r=gt(e),l={lane:r,action:n,hasEagerState:!1,eagerState:null,next:null};if(ld(e))od(t,l);else{var o=e.alternate;if(e.lanes===0&&(o===null||o.lanes===0)&&(o=t.lastRenderedReducer,o!==null))try{var i=t.lastRenderedState,a=o(i,n);if(l.hasEagerState=!0,l.eagerState=a,Fe(a,i)){var u=t.interleaved;u===null?(l.next=l,Oa(t)):(l.next=u.next,u.next=l),t.interleaved=l;return}}catch(d){}finally{}n=Lc(e,t,l,r),n!==null&&(l=ue(),Me(n,e,r,l),id(n,t,r))}}function ld(e){var t=e.alternate;return e===W||t!==null&&t===W}function od(e,t){ur=ao=!0;var n=e.pending;n===null?t.next=t:(t.next=n.next,n.next=t),e.pending=t}function id(e,t,n){if((n&4194240)!==0){var r=t.lanes;r&=e.pendingLanes,n|=r,t.lanes=n,wa(e,n)}}function Ie(e,t){if(e&&e.defaultProps){t=H({},t),e=e.defaultProps;for(var n in e)t[n]===void 0&&(t[n]=e[n]);return t}return t}function Gi(e,t,n,r){t=e.memoizedState,n=n(r,t),n=n===null||n===void 0?t:H({},t,n),e.memoizedState=n,e.lanes===0&&(e.updateQueue.baseState=n)}function gs(e,t,n,r,l,o,i){return e=e.stateNode,typeof e.shouldComponentUpdate==="function"?e.shouldComponentUpdate(r,o,i):t.prototype&&t.prototype.isPureReactComponent?!wr(n,r)||!wr(l,o):!0}function ad(e,t,n){var r=!1,l=kt,o=t.contextType;return typeof o==="object"&&o!==null?o=_e(o):(l=pe(t)?Bt:oe.current,r=t.contextTypes,o=(r=r!==null&&r!==void 0)?wn(e,l):kt),t=new t(n,o),e.memoizedState=t.state!==null&&t.state!==void 0?t.state:null,t.updater=xo,e.stateNode=t,t._reactInternals=e,r&&(e=e.stateNode,e.__reactInternalMemoizedUnmaskedChildContext=l,e.__reactInternalMemoizedMaskedChildContext=o),t}function ys(e,t,n,r){e=t.state,typeof t.componentWillReceiveProps==="function"&&t.componentWillReceiveProps(n,r),typeof t.UNSAFE_componentWillReceiveProps==="function"&&t.UNSAFE_componentWillReceiveProps(n,r),t.state!==e&&xo.enqueueReplaceState(t,t.state,null)}function Zi(e,t,n,r){var l=e.stateNode;l.props=n,l.state=e.memoizedState,l.refs={},Ma(e);var o=t.contextType;typeof o==="object"&&o!==null?l.context=_e(o):(o=pe(t)?Bt:oe.current,l.context=wn(e,o)),l.state=e.memoizedState,o=t.getDerivedStateFromProps,typeof o==="function"&&(Gi(e,t,o,n),l.state=e.memoizedState),typeof t.getDerivedStateFromProps==="function"||typeof l.getSnapshotBeforeUpdate==="function"||typeof l.UNSAFE_componentWillMount!=="function"&&typeof l.componentWillMount!=="function"||(t=l.state,typeof l.componentWillMount==="function"&&l.componentWillMount(),typeof l.UNSAFE_componentWillMount==="function"&&l.UNSAFE_componentWillMount(),t!==l.state&&xo.enqueueReplaceState(l,l.state,null),oo(e,n,l,r),l.state=e.memoizedState),typeof l.componentDidMount==="function"&&(e.flags|=4194308)}function Nn(e,t){try{var n="",r=t;do n+=Jp(r),r=r.return;while(r);var l=n}catch(o){l=`
Error generating stack: `+o.message+`
`+o.stack}return{value:e,source:t,stack:l,digest:null}}function pi(e,t,n){return{value:e,source:null,stack:n!=null?n:null,digest:t!=null?t:null}}function Ji(e,t){try{console.error(t.value)}catch(n){setTimeout(function(){throw n})}}function ud(e,t,n){n=Ge(-1,n),n.tag=3,n.payload={element:null};var r=t.value;return n.callback=function(){co||(co=!0,aa=r),Ji(e,t)},n}function sd(e,t,n){n=Ge(-1,n),n.tag=3;var r=e.type.getDerivedStateFromError;if(typeof r==="function"){var l=t.value;n.payload=function(){return r(l)},n.callback=function(){Ji(e,t)}}var o=e.stateNode;return o!==null&&typeof o.componentDidCatch==="function"&&(n.callback=function(){Ji(e,t),typeof r!=="function"&&(vt===null?vt=new Set([this]):vt.add(this));var i=t.stack;this.componentDidCatch(t.value,{componentStack:i!==null?i:""})}),n}function ws(e,t,n){var r=e.pingCache;if(r===null){r=e.pingCache=new xh;var l=new Set;r.set(t,l)}else l=r.get(t),l===void 0&&(l=new Set,r.set(t,l));l.has(n)||(l.add(n),e=Rh.bind(null,e,t,n),t.then(e,e))}function ks(e){do{var t;if(t=e.tag===13)t=e.memoizedState,t=t!==null?t.dehydrated!==null?!0:!1:!0;if(t)return e;e=e.return}while(e!==null);return null}function Ss(e,t,n,r,l){if((e.mode&1)===0)return e===t?e.flags|=65536:(e.flags|=128,n.flags|=131072,n.flags&=-52805,n.tag===1&&(n.alternate===null?n.tag=17:(t=Ge(-1,1),t.tag=2,ht(n,t,1))),n.lanes|=1),e;return e.flags|=65536,e.lanes=l,e}function ae(e,t,n,r){t.child=e===null?Bc(t,null,n,r):Sn(t,e.child,n,r)}function xs(e,t,n,r,l){n=n.render;var o=t.ref;if(vn(t,l),r=La(e,t,n,r,o,l),n=Va(),e!==null&&!de)return t.updateQueue=e.updateQueue,t.flags&=-2053,e.lanes&=~l,je(e,t,l);return L&&n&&Pa(t),t.flags|=1,ae(e,t,r,l),t.child}function Ns(e,t,n,r,l){if(e===null){var o=n.type;if(typeof o==="function"&&!Za(o)&&o.defaultProps===void 0&&n.compare===null&&n.defaultProps===void 0)return t.tag=15,t.type=o,cd(e,t,o,r,l);return e=Hl(n.type,null,r,t,t.mode,l),e.ref=t.ref,e.return=t,t.child=e}if(o=e.child,(e.lanes&l)===0){var i=o.memoizedProps;if(n=n.compare,n=n!==null?n:wr,n(i,r)&&e.ref===t.ref)return je(e,t,l)}return t.flags|=1,e=yt(o,r),e.ref=t.ref,e.return=t,t.child=e}function cd(e,t,n,r,l){if(e!==null){var o=e.memoizedProps;if(wr(o,r)&&e.ref===t.ref)if(de=!1,t.pendingProps=r=o,(e.lanes&l)!==0)(e.flags&131072)!==0&&(de=!0);else return t.lanes=e.lanes,je(e,t,l)}return qi(e,t,n,r,l)}function dd(e,t,n){var r=t.pendingProps,l=r.children,o=e!==null?e.memoizedState:null;if(r.mode==="hidden")if((t.mode&1)===0)t.memoizedState={baseLanes:0,cachePool:null,transitions:null},F(dn,ge),ge|=n;else{if((n&1073741824)===0)return e=o!==null?o.baseLanes|n:n,t.lanes=t.childLanes=1073741824,t.memoizedState={baseLanes:e,cachePool:null,transitions:null},t.updateQueue=null,F(dn,ge),ge|=e,null;t.memoizedState={baseLanes:0,cachePool:null,transitions:null},r=o!==null?o.baseLanes:n,F(dn,ge),ge|=r}else o!==null?(r=o.baseLanes|n,t.memoizedState=null):r=n,F(dn,ge),ge|=r;return ae(e,t,l,n),t.child}function fd(e,t){var n=t.ref;if(e===null&&n!==null||e!==null&&e.ref!==n)t.flags|=512,t.flags|=2097152}function qi(e,t,n,r,l){var o=pe(n)?Bt:oe.current;if(o=wn(t,o),vn(t,l),n=La(e,t,n,r,o,l),r=Va(),e!==null&&!de)return t.updateQueue=e.updateQueue,t.flags&=-2053,e.lanes&=~l,je(e,t,l);return L&&r&&Pa(t),t.flags|=1,ae(e,t,n,l),t.child}function Es(e,t,n,r,l){if(pe(n)){var o=!0;eo(t)}else o=!1;if(vn(t,l),t.stateNode===null)Vl(e,t),ad(t,n,r),Zi(t,n,r,l),r=!0;else if(e===null){var{stateNode:i,memoizedProps:a}=t;i.props=a;var u=i.context,d=n.contextType;typeof d==="object"&&d!==null?d=_e(d):(d=pe(n)?Bt:oe.current,d=wn(t,d));var h=n.getDerivedStateFromProps,w=typeof h==="function"||typeof i.getSnapshotBeforeUpdate==="function";w||typeof i.UNSAFE_componentWillReceiveProps!=="function"&&typeof i.componentWillReceiveProps!=="function"||(a!==r||u!==d)&&ys(t,i,r,d),it=!1;var v=t.memoizedState;i.state=v,oo(t,r,i,l),u=t.memoizedState,a!==r||v!==u||fe.current||it?(typeof h==="function"&&(Gi(t,n,h,r),u=t.memoizedState),(a=it||gs(t,n,a,r,v,u,d))?(w||typeof i.UNSAFE_componentWillMount!=="function"&&typeof i.componentWillMount!=="function"||(typeof i.componentWillMount==="function"&&i.componentWillMount(),typeof i.UNSAFE_componentWillMount==="function"&&i.UNSAFE_componentWillMount()),typeof i.componentDidMount==="function"&&(t.flags|=4194308)):(typeof i.componentDidMount==="function"&&(t.flags|=4194308),t.memoizedProps=r,t.memoizedState=u),i.props=r,i.state=u,i.context=d,r=a):(typeof i.componentDidMount==="function"&&(t.flags|=4194308),r=!1)}else{i=t.stateNode,Vc(e,t),a=t.memoizedProps,d=t.type===t.elementType?a:Ie(t.type,a),i.props=d,w=t.pendingProps,v=i.context,u=n.contextType,typeof u==="object"&&u!==null?u=_e(u):(u=pe(n)?Bt:oe.current,u=wn(t,u));var x=n.getDerivedStateFromProps;(h=typeof x==="function"||typeof i.getSnapshotBeforeUpdate==="function")||typeof i.UNSAFE_componentWillReceiveProps!=="function"&&typeof i.componentWillReceiveProps!=="function"||(a!==w||v!==u)&&ys(t,i,r,u),it=!1,v=t.memoizedState,i.state=v,oo(t,r,i,l);var N=t.memoizedState;a!==w||v!==N||fe.current||it?(typeof x==="function"&&(Gi(t,n,x,r),N=t.memoizedState),(d=it||gs(t,n,d,r,v,N,u)||!1)?(h||typeof i.UNSAFE_componentWillUpdate!=="function"&&typeof i.componentWillUpdate!=="function"||(typeof i.componentWillUpdate==="function"&&i.componentWillUpdate(r,N,u),typeof i.UNSAFE_componentWillUpdate==="function"&&i.UNSAFE_componentWillUpdate(r,N,u)),typeof i.componentDidUpdate==="function"&&(t.flags|=4),typeof i.getSnapshotBeforeUpdate==="function"&&(t.flags|=1024)):(typeof i.componentDidUpdate!=="function"||a===e.memoizedProps&&v===e.memoizedState||(t.flags|=4),typeof i.getSnapshotBeforeUpdate!=="function"||a===e.memoizedProps&&v===e.memoizedState||(t.flags|=1024),t.memoizedProps=r,t.memoizedState=N),i.props=r,i.state=N,i.context=u,r=d):(typeof i.componentDidUpdate!=="function"||a===e.memoizedProps&&v===e.memoizedState||(t.flags|=4),typeof i.getSnapshotBeforeUpdate!=="function"||a===e.memoizedProps&&v===e.memoizedState||(t.flags|=1024),r=!1)}return ji(e,t,n,r,o,l)}function ji(e,t,n,r,l,o){fd(e,t);var i=(t.flags&128)!==0;if(!r&&!i)return l&&ss(t,n,!1),je(e,t,o);r=t.stateNode,Nh.current=t;var a=i&&typeof n.getDerivedStateFromError!=="function"?null:r.render();return t.flags|=1,e!==null&&i?(t.child=Sn(t,e.child,null,o),t.child=Sn(t,null,a,o)):ae(e,t,a,o),t.memoizedState=r.state,l&&ss(t,n,!0),t.child}function pd(e){var t=e.stateNode;t.pendingContext?us(e,t.pendingContext,t.pendingContext!==t.context):t.context&&us(e,t.context,!1),Fa(e,t.containerInfo)}function Cs(e,t,n,r,l){return kn(),Ta(l),t.flags|=256,ae(e,t,n,r),t.child}function ta(e){return{baseLanes:e,cachePool:null,transitions:null}}function md(e,t,n){var r=t.pendingProps,l=$.current,o=!1,i=(t.flags&128)!==0,a;if((a=i)||(a=e!==null&&e.memoizedState===null?!1:(l&2)!==0),a)o=!0,t.flags&=-129;else if(e===null||e.memoizedState!==null)l|=1;if(F($,l&1),e===null){if(Yi(t),e=t.memoizedState,e!==null&&(e=e.dehydrated,e!==null))return(t.mode&1)===0?t.lanes=1:e.data==="$!"?t.lanes=8:t.lanes=1073741824,null;return i=r.children,e=r.fallback,o?(r=t.mode,o=t.child,i={mode:"hidden",children:i},(r&1)===0&&o!==null?(o.childLanes=0,o.pendingProps=i):o=Co(i,r,0,null),e=bt(e,r,n,null),o.return=t,e.return=t,o.sibling=e,t.child=o,t.child.memoizedState=ta(n),t.memoizedState=ea,e):Ha(t,i)}if(l=e.memoizedState,l!==null&&(a=l.dehydrated,a!==null))return Eh(e,t,i,r,a,l,n);if(o){o=r.fallback,i=t.mode,l=e.child,a=l.sibling;var u={mode:"hidden",children:r.children};return(i&1)===0&&t.child!==l?(r=t.child,r.childLanes=0,r.pendingProps=u,t.deletions=null):(r=yt(l,u),r.subtreeFlags=l.subtreeFlags&14680064),a!==null?o=yt(a,o):(o=bt(o,i,n,null),o.flags|=2),o.return=t,r.return=t,r.sibling=o,t.child=r,r=o,o=t.child,i=e.child.memoizedState,i=i===null?ta(n):{baseLanes:i.baseLanes|n,cachePool:null,transitions:i.transitions},o.memoizedState=i,o.childLanes=e.childLanes&~n,t.memoizedState=ea,r}return o=e.child,e=o.sibling,r=yt(o,{mode:"visible",children:r.children}),(t.mode&1)===0&&(r.lanes=n),r.return=t,r.sibling=null,e!==null&&(n=t.deletions,n===null?(t.deletions=[e],t.flags|=16):n.push(e)),t.child=r,t.memoizedState=null,r}function Ha(e,t){return t=Co({mode:"visible",children:t},e.mode,0,null),t.return=e,e.child=t}function Il(e,t,n,r){return r!==null&&Ta(r),Sn(t,e.child,null,n),e=Ha(t,t.pendingProps.children),e.flags|=2,t.memoizedState=null,e}function Eh(e,t,n,r,l,o,i){if(n){if(t.flags&256)return t.flags&=-257,r=pi(Error(k(422))),Il(e,t,i,r);if(t.memoizedState!==null)return t.child=e.child,t.flags|=128,null;return o=r.fallback,l=t.mode,r=Co({mode:"visible",children:r.children},l,0,null),o=bt(o,l,i,null),o.flags|=2,r.return=t,o.return=t,r.sibling=o,t.child=r,(t.mode&1)!==0&&Sn(t,e.child,null,i),t.child.memoizedState=ta(i),t.memoizedState=ea,o}if((t.mode&1)===0)return Il(e,t,i,null);if(l.data==="$!"){if(r=l.nextSibling&&l.nextSibling.dataset,r)var a=r.dgst;return r=a,o=Error(k(419)),r=pi(o,r,void 0),Il(e,t,i,r)}if(a=(i&e.childLanes)!==0,de||a){if(r=J,r!==null){switch(i&-i){case 4:l=2;break;case 16:l=8;break;case 64:case 128:case 256:case 512:case 1024:case 2048:case 4096:case 8192:case 16384:case 32768:case 65536:case 131072:case 262144:case 524288:case 1048576:case 2097152:case 4194304:case 8388608:case 16777216:case 33554432:case 67108864:l=32;break;case 536870912:l=268435456;break;default:l=0}l=(l&(r.suspendedLanes|i))!==0?0:l,l!==0&&l!==o.retryLane&&(o.retryLane=l,qe(e,l),Me(r,e,l,-1))}return Ga(),r=pi(Error(k(421))),Il(e,t,i,r)}if(l.data==="$?")return t.flags|=128,t.child=e.child,t=bh.bind(null,e),l._reactRetry=t,null;return e=o.treeContext,ye=mt(l.nextSibling),we=t,L=!0,De=null,e!==null&&(xe[Ne++]=Ye,xe[Ne++]=Xe,xe[Ne++]=Lt,Ye=e.id,Xe=e.overflow,Lt=t),t=Ha(t,r.children),t.flags|=4096,t}function _s(e,t,n){e.lanes|=t;var r=e.alternate;r!==null&&(r.lanes|=t),Xi(e.return,t,n)}function mi(e,t,n,r,l){var o=e.memoizedState;o===null?e.memoizedState={isBackwards:t,rendering:null,renderingStartTime:0,last:r,tail:n,tailMode:l}:(o.isBackwards=t,o.rendering=null,o.renderingStartTime=0,o.last=r,o.tail=n,o.tailMode=l)}function hd(e,t,n){var r=t.pendingProps,l=r.revealOrder,o=r.tail;if(ae(e,t,r.children,n),r=$.current,(r&2)!==0)r=r&1|2,t.flags|=128;else{if(e!==null&&(e.flags&128)!==0)e:for(e=t.child;e!==null;){if(e.tag===13)e.memoizedState!==null&&_s(e,n,t);else if(e.tag===19)_s(e,n,t);else if(e.child!==null){e.child.return=e,e=e.child;continue}if(e===t)break e;for(;e.sibling===null;){if(e.return===null||e.return===t)break e;e=e.return}e.sibling.return=e.return,e=e.sibling}r&=1}if(F($,r),(t.mode&1)===0)t.memoizedState=null;else switch(l){case"forwards":n=t.child;for(l=null;n!==null;)e=n.alternate,e!==null&&io(e)===null&&(l=n),n=n.sibling;n=l,n===null?(l=t.child,t.child=null):(l=n.sibling,n.sibling=null),mi(t,!1,l,n,o);break;case"backwards":n=null,l=t.child;for(t.child=null;l!==null;){if(e=l.alternate,e!==null&&io(e)===null){t.child=l;break}e=l.sibling,l.sibling=n,n=l,l=e}mi(t,!0,n,null,o);break;case"together":mi(t,!1,null,null,void 0);break;default:t.memoizedState=null}return t.child}function Vl(e,t){(t.mode&1)===0&&e!==null&&(e.alternate=null,t.alternate=null,t.flags|=2)}function je(e,t,n){if(e!==null&&(t.dependencies=e.dependencies),$t|=t.lanes,(n&t.childLanes)===0)return null;if(e!==null&&t.child!==e.child)throw Error(k(153));if(t.child!==null){e=t.child,n=yt(e,e.pendingProps),t.child=n;for(n.return=t;e.sibling!==null;)e=e.sibling,n=n.sibling=yt(e,e.pendingProps),n.return=t;n.sibling=null}return t.child}function Ch(e,t,n){switch(t.tag){case 3:pd(t),kn();break;case 5:$c(t);break;case 1:pe(t.type)&&eo(t);break;case 4:Fa(t,t.stateNode.containerInfo);break;case 10:var r=t.type._context,l=t.memoizedProps.value;F(ro,r._currentValue),r._currentValue=l;break;case 13:if(r=t.memoizedState,r!==null){if(r.dehydrated!==null)return F($,$.current&1),t.flags|=128,null;if((n&t.child.childLanes)!==0)return md(e,t,n);return F($,$.current&1),e=je(e,t,n),e!==null?e.sibling:null}F($,$.current&1);break;case 19:if(r=(n&t.childLanes)!==0,(e.flags&128)!==0){if(r)return hd(e,t,n);t.flags|=128}if(l=t.memoizedState,l!==null&&(l.rendering=null,l.tail=null,l.lastEffect=null),F($,$.current),r)break;else return null;case 22:case 23:return t.lanes=0,dd(e,t,n)}return je(e,t,n)}function Yn(e,t){if(!L)switch(e.tailMode){case"hidden":t=e.tail;for(var n=null;t!==null;)t.alternate!==null&&(n=t),t=t.sibling;n===null?e.tail=null:n.sibling=null;break;case"collapsed":n=e.tail;for(var r=null;n!==null;)n.alternate!==null&&(r=n),n=n.sibling;r===null?t||e.tail===null?e.tail=null:e.tail.sibling=null:r.sibling=null}}function re(e){var t=e.alternate!==null&&e.alternate.child===e.child,n=0,r=0;if(t)for(var l=e.child;l!==null;)n|=l.lanes|l.childLanes,r|=l.subtreeFlags&14680064,r|=l.flags&14680064,l.return=e,l=l.sibling;else for(l=e.child;l!==null;)n|=l.lanes|l.childLanes,r|=l.subtreeFlags,r|=l.flags,l.return=e,l=l.sibling;return e.subtreeFlags|=r,e.childLanes=n,t}function _h(e,t,n){var r=t.pendingProps;switch(za(t),t.tag){case 2:case 16:case 15:case 0:case 11:case 7:case 8:case 12:case 9:case 14:return re(t),null;case 1:return pe(t.type)&&jl(),re(t),null;case 3:if(r=t.stateNode,xn(),B(fe),B(oe),ba(),r.pendingContext&&(r.context=r.pendingContext,r.pendingContext=null),e===null||e.child===null)zl(t)?t.flags|=4:e===null||e.memoizedState.isDehydrated&&(t.flags&256)===0||(t.flags|=1024,De!==null&&(ca(De),De=null));return na(e,t),re(t),null;case 5:Ra(t);var l=Ft(Er.current);if(n=t.type,e!==null&&t.stateNode!=null)gd(e,t,n,r,l),e.ref!==t.ref&&(t.flags|=512,t.flags|=2097152);else{if(!r){if(t.stateNode===null)throw Error(k(166));return re(t),null}if(e=Ft(We.current),zl(t)){r=t.stateNode,n=t.type;var o=t.memoizedProps;switch(r[Ve]=t,r[xr]=o,e=(t.mode&1)!==0,n){case"dialog":b("cancel",r),b("close",r);break;case"iframe":case"object":case"embed":b("load",r);break;case"video":case"audio":for(l=0;l<nr.length;l++)b(nr[l],r);break;case"source":b("error",r);break;case"img":case"image":case"link":b("error",r),b("load",r);break;case"details":b("toggle",r);break;case"input":Ru(r,o),b("invalid",r);break;case"select":r._wrapperState={wasMultiple:!!o.multiple},b("invalid",r);break;case"textarea":Bu(r,o),b("invalid",r)}Pi(n,o),l=null;for(var i in o)if(o.hasOwnProperty(i)){var a=o[i];i==="children"?typeof a==="string"?r.textContent!==a&&(o.suppressHydrationWarning!==!0&&Pl(r.textContent,a,e),l=["children",a]):typeof a==="number"&&r.textContent!==""+a&&(o.suppressHydrationWarning!==!0&&Pl(r.textContent,a,e),l=["children",""+a]):fr.hasOwnProperty(i)&&a!=null&&i==="onScroll"&&b("scroll",r)}switch(n){case"input":wl(r),bu(r,o,!0);break;case"textarea":wl(r),Lu(r);break;case"select":case"option":break;default:typeof o.onClick==="function"&&(r.onclick=ql)}r=l,t.updateQueue=r,r!==null&&(t.flags|=4)}else{i=l.nodeType===9?l:l.ownerDocument,e==="http://www.w3.org/1999/xhtml"&&(e=Ks(n)),e==="http://www.w3.org/1999/xhtml"?n==="script"?(e=i.createElement("div"),e.innerHTML="<script><\/script>",e=e.removeChild(e.firstChild)):typeof r.is==="string"?e=i.createElement(n,{is:r.is}):(e=i.createElement(n),n==="select"&&(i=e,r.multiple?i.multiple=!0:r.size&&(i.size=r.size))):e=i.createElementNS(e,n),e[Ve]=t,e[xr]=r,vd(e,t,!1,!1),t.stateNode=e;e:{switch(i=zi(n,r),n){case"dialog":b("cancel",e),b("close",e),l=r;break;case"iframe":case"object":case"embed":b("load",e),l=r;break;case"video":case"audio":for(l=0;l<nr.length;l++)b(nr[l],e);l=r;break;case"source":b("error",e),l=r;break;case"img":case"image":case"link":b("error",e),b("load",e),l=r;break;case"details":b("toggle",e),l=r;break;case"input":Ru(e,r),l=xi(e,r),b("invalid",e);break;case"option":l=r;break;case"select":e._wrapperState={wasMultiple:!!r.multiple},l=H({},r,{value:void 0}),b("invalid",e);break;case"textarea":Bu(e,r),l=Ci(e,r),b("invalid",e);break;default:l=r}Pi(n,l),a=l;for(o in a)if(a.hasOwnProperty(o)){var u=a[o];o==="style"?Gs(e,u):o==="dangerouslySetInnerHTML"?(u=u?u.__html:void 0,u!=null&&Ys(e,u)):o==="children"?typeof u==="string"?(n!=="textarea"||u!=="")&&pr(e,u):typeof u==="number"&&pr(e,""+u):o!=="suppressContentEditableWarning"&&o!=="suppressHydrationWarning"&&o!=="autoFocus"&&(fr.hasOwnProperty(o)?u!=null&&o==="onScroll"&&b("scroll",e):u!=null&&pa(e,o,u,i))}switch(n){case"input":wl(e),bu(e,r,!1);break;case"textarea":wl(e),Lu(e);break;case"option":r.value!=null&&e.setAttribute("value",""+wt(r.value));break;case"select":e.multiple=!!r.multiple,o=r.value,o!=null?fn(e,!!r.multiple,o,!1):r.defaultValue!=null&&fn(e,!!r.multiple,r.defaultValue,!0);break;default:typeof l.onClick==="function"&&(e.onclick=ql)}switch(n){case"button":case"input":case"select":case"textarea":r=!!r.autoFocus;break e;case"img":r=!0;break e;default:r=!1}}r&&(t.flags|=4)}t.ref!==null&&(t.flags|=512,t.flags|=2097152)}return re(t),null;case 6:if(e&&t.stateNode!=null)yd(e,t,e.memoizedProps,r);else{if(typeof r!=="string"&&t.stateNode===null)throw Error(k(166));if(n=Ft(Er.current),Ft(We.current),zl(t)){if(r=t.stateNode,n=t.memoizedProps,r[Ve]=t,o=r.nodeValue!==n){if(e=we,e!==null)switch(e.tag){case 3:Pl(r.nodeValue,n,(e.mode&1)!==0);break;case 5:e.memoizedProps.suppressHydrationWarning!==!0&&Pl(r.nodeValue,n,(e.mode&1)!==0)}}o&&(t.flags|=4)}else r=(n.nodeType===9?n:n.ownerDocument).createTextNode(r),r[Ve]=t,t.stateNode=r}return re(t),null;case 13:if(B($),r=t.memoizedState,e===null||e.memoizedState!==null&&e.memoizedState.dehydrated!==null){if(L&&ye!==null&&(t.mode&1)!==0&&(t.flags&128)===0)Rc(),kn(),t.flags|=98560,o=!1;else if(o=zl(t),r!==null&&r.dehydrated!==null){if(e===null){if(!o)throw Error(k(318));if(o=t.memoizedState,o=o!==null?o.dehydrated:null,!o)throw Error(k(317));o[Ve]=t}else kn(),(t.flags&128)===0&&(t.memoizedState=null),t.flags|=4;re(t),o=!1}else De!==null&&(ca(De),De=null),o=!0;if(!o)return t.flags&65536?t:null}if((t.flags&128)!==0)return t.lanes=n,t;return r=r!==null,r!==(e!==null&&e.memoizedState!==null)&&r&&(t.child.flags|=8192,(t.mode&1)!==0&&(e===null||($.current&1)!==0?G===0&&(G=3):Ga())),t.updateQueue!==null&&(t.flags|=4),re(t),null;case 4:return xn(),na(e,t),e===null&&kr(t.stateNode.containerInfo),re(t),null;case 10:return Da(t.type._context),re(t),null;case 17:return pe(t.type)&&jl(),re(t),null;case 19:if(B($),o=t.memoizedState,o===null)return re(t),null;if(r=(t.flags&128)!==0,i=o.rendering,i===null)if(r)Yn(o,!1);else{if(G!==0||e!==null&&(e.flags&128)!==0)for(e=t.child;e!==null;){if(i=io(e),i!==null){t.flags|=128,Yn(o,!1),r=i.updateQueue,r!==null&&(t.updateQueue=r,t.flags|=4),t.subtreeFlags=0,r=n;for(n=t.child;n!==null;)o=n,e=r,o.flags&=14680066,i=o.alternate,i===null?(o.childLanes=0,o.lanes=e,o.child=null,o.subtreeFlags=0,o.memoizedProps=null,o.memoizedState=null,o.updateQueue=null,o.dependencies=null,o.stateNode=null):(o.childLanes=i.childLanes,o.lanes=i.lanes,o.child=i.child,o.subtreeFlags=0,o.deletions=null,o.memoizedProps=i.memoizedProps,o.memoizedState=i.memoizedState,o.updateQueue=i.updateQueue,o.type=i.type,e=i.dependencies,o.dependencies=e===null?null:{lanes:e.lanes,firstContext:e.firstContext}),n=n.sibling;return F($,$.current&1|2),t.child}e=e.sibling}o.tail!==null&&K()>En&&(t.flags|=128,r=!0,Yn(o,!1),t.lanes=4194304)}else{if(!r)if(e=io(i),e!==null){if(t.flags|=128,r=!0,n=e.updateQueue,n!==null&&(t.updateQueue=n,t.flags|=4),Yn(o,!0),o.tail===null&&o.tailMode==="hidden"&&!i.alternate&&!L)return re(t),null}else 2*K()-o.renderingStartTime>En&&n!==1073741824&&(t.flags|=128,r=!0,Yn(o,!1),t.lanes=4194304);o.isBackwards?(i.sibling=t.child,t.child=i):(n=o.last,n!==null?n.sibling=i:t.child=i,o.last=i)}if(o.tail!==null)return t=o.tail,o.rendering=t,o.tail=t.sibling,o.renderingStartTime=K(),t.sibling=null,n=$.current,F($,r?n&1|2:n&1),t;return re(t),null;case 22:case 23:return Xa(),r=t.memoizedState!==null,e!==null&&e.memoizedState!==null!==r&&(t.flags|=8192),r&&(t.mode&1)!==0?(ge&1073741824)!==0&&(re(t),t.subtreeFlags&6&&(t.flags|=8192)):re(t),null;case 24:return null;case 25:return null}throw Error(k(156,t.tag))}function Ph(e,t){switch(za(t),t.tag){case 1:return pe(t.type)&&jl(),e=t.flags,e&65536?(t.flags=e&-65537|128,t):null;case 3:return xn(),B(fe),B(oe),ba(),e=t.flags,(e&65536)!==0&&(e&128)===0?(t.flags=e&-65537|128,t):null;case 5:return Ra(t),null;case 13:if(B($),e=t.memoizedState,e!==null&&e.dehydrated!==null){if(t.alternate===null)throw Error(k(340));kn()}return e=t.flags,e&65536?(t.flags=e&-65537|128,t):null;case 19:return B($),null;case 4:return xn(),null;case 10:return Da(t.type._context),null;case 22:case 23:return Xa(),null;case 24:return null;default:return null}}function cn(e,t){var n=e.ref;if(n!==null)if(typeof n==="function")try{n(null)}catch(r){U(e,t,r)}else n.current=null}function ra(e,t,n){try{n()}catch(r){U(e,t,r)}}function Th(e,t){if(Vi=Gl,e=Nc(),_a(e)){if("selectionStart"in e)var n={start:e.selectionStart,end:e.selectionEnd};else e:{n=(n=e.ownerDocument)&&n.defaultView||window;var r=n.getSelection&&n.getSelection();if(r&&r.rangeCount!==0){n=r.anchorNode;var{anchorOffset:l,focusNode:o}=r;r=r.focusOffset;try{n.nodeType,o.nodeType}catch(g){n=null;break e}var i=0,a=-1,u=-1,d=0,h=0,w=e,v=null;t:for(;;){for(var x;;){if(w!==n||l!==0&&w.nodeType!==3||(a=i+l),w!==o||r!==0&&w.nodeType!==3||(u=i+r),w.nodeType===3&&(i+=w.nodeValue.length),(x=w.firstChild)===null)break;v=w,w=x}for(;;){if(w===e)break t;if(v===n&&++d===l&&(a=i),v===o&&++h===r&&(u=i),(x=w.nextSibling)!==null)break;w=v,v=w.parentNode}w=x}n=a===-1||u===-1?null:{start:a,end:u}}else n=null}n=n||{start:0,end:0}}else n=null;$i={focusedElem:e,selectionRange:n},Gl=!1;for(C=t;C!==null;)if(t=C,e=t.child,(t.subtreeFlags&1028)!==0&&e!==null)e.return=t,C=e;else for(;C!==null;){t=C;try{var N=t.alternate;if((t.flags&1024)!==0)switch(t.tag){case 0:case 11:case 15:break;case 1:if(N!==null){var{memoizedProps:_,memoizedState:R}=N,f=t.stateNode,s=f.getSnapshotBeforeUpdate(t.elementType===t.type?_:Ie(t.type,_),R);f.__reactInternalSnapshotBeforeUpdate=s}break;case 3:var p=t.stateNode.containerInfo;p.nodeType===1?p.textContent="":p.nodeType===9&&p.documentElement&&p.removeChild(p.documentElement);break;case 5:case 6:case 4:case 17:break;default:throw Error(k(163))}}catch(g){U(t,t.return,g)}if(e=t.sibling,e!==null){e.return=t.return,C=e;break}C=t.return}return N=Ps,Ps=!1,N}function sr(e,t,n){var r=t.updateQueue;if(r=r!==null?r.lastEffect:null,r!==null){var l=r=r.next;do{if((l.tag&e)===e){var o=l.destroy;l.destroy=void 0,o!==void 0&&ra(t,n,o)}l=l.next}while(l!==r)}}function No(e,t){if(t=t.updateQueue,t=t!==null?t.lastEffect:null,t!==null){var n=t=t.next;do{if((n.tag&e)===e){var r=n.create;n.destroy=r()}n=n.next}while(n!==t)}}function la(e){var t=e.ref;if(t!==null){var n=e.stateNode;switch(e.tag){case 5:e=n;break;default:e=n}typeof t==="function"?t(e):t.current=e}}function wd(e){var t=e.alternate;t!==null&&(e.alternate=null,wd(t)),e.child=null,e.deletions=null,e.sibling=null,e.tag===5&&(t=e.stateNode,t!==null&&(delete t[Ve],delete t[xr],delete t[Ui],delete t[dh],delete t[fh])),e.stateNode=null,e.return=null,e.dependencies=null,e.memoizedProps=null,e.memoizedState=null,e.pendingProps=null,e.stateNode=null,e.updateQueue=null}function kd(e){return e.tag===5||e.tag===3||e.tag===4}function zs(e){e:for(;;){for(;e.sibling===null;){if(e.return===null||kd(e.return))return null;e=e.return}e.sibling.return=e.return;for(e=e.sibling;e.tag!==5&&e.tag!==6&&e.tag!==18;){if(e.flags&2)continue e;if(e.child===null||e.tag===4)continue e;else e.child.return=e,e=e.child}if(!(e.flags&2))return e.stateNode}}function oa(e,t,n){var r=e.tag;if(r===5||r===6)e=e.stateNode,t?n.nodeType===8?n.parentNode.insertBefore(e,t):n.insertBefore(e,t):(n.nodeType===8?(t=n.parentNode,t.insertBefore(e,n)):(t=n,t.appendChild(e)),n=n._reactRootContainer,n!==null&&n!==void 0||t.onclick!==null||(t.onclick=ql));else if(r!==4&&(e=e.child,e!==null))for(oa(e,t,n),e=e.sibling;e!==null;)oa(e,t,n),e=e.sibling}function ia(e,t,n){var r=e.tag;if(r===5||r===6)e=e.stateNode,t?n.insertBefore(e,t):n.appendChild(e);else if(r!==4&&(e=e.child,e!==null))for(ia(e,t,n),e=e.sibling;e!==null;)ia(e,t,n),e=e.sibling}function lt(e,t,n){for(n=n.child;n!==null;)Sd(e,t,n),n=n.sibling}function Sd(e,t,n){if($e&&typeof $e.onCommitFiberUnmount==="function")try{$e.onCommitFiberUnmount(ho,n)}catch(a){}switch(n.tag){case 5:le||cn(n,t);case 6:var r=q,l=Ae;q=null,lt(e,t,n),q=r,Ae=l,q!==null&&(Ae?(e=q,n=n.stateNode,e.nodeType===8?e.parentNode.removeChild(n):e.removeChild(n)):q.removeChild(n.stateNode));break;case 18:q!==null&&(Ae?(e=q,n=n.stateNode,e.nodeType===8?ai(e.parentNode,n):e.nodeType===1&&ai(e,n),gr(e)):ai(q,n.stateNode));break;case 4:r=q,l=Ae,q=n.stateNode.containerInfo,Ae=!0,lt(e,t,n),q=r,Ae=l;break;case 0:case 11:case 14:case 15:if(!le&&(r=n.updateQueue,r!==null&&(r=r.lastEffect,r!==null))){l=r=r.next;do{var o=l,i=o.destroy;o=o.tag,i!==void 0&&((o&2)!==0?ra(n,t,i):(o&4)!==0&&ra(n,t,i)),l=l.next}while(l!==r)}lt(e,t,n);break;case 1:if(!le&&(cn(n,t),r=n.stateNode,typeof r.componentWillUnmount==="function"))try{r.props=n.memoizedProps,r.state=n.memoizedState,r.componentWillUnmount()}catch(a){U(n,t,a)}lt(e,t,n);break;case 21:lt(e,t,n);break;case 22:n.mode&1?(le=(r=le)||n.memoizedState!==null,lt(e,t,n),le=r):lt(e,t,n);break;default:lt(e,t,n)}}function Ts(e){var t=e.updateQueue;if(t!==null){e.updateQueue=null;var n=e.stateNode;n===null&&(n=e.stateNode=new zh),t.forEach(function(r){var l=Bh.bind(null,e,r);n.has(r)||(n.add(r),r.then(l,l))})}}function Te(e,t){var n=t.deletions;if(n!==null)for(var r=0;r<n.length;r++){var l=n[r];try{var o=e,i=t,a=i;e:for(;a!==null;){switch(a.tag){case 5:q=a.stateNode,Ae=!1;break e;case 3:q=a.stateNode.containerInfo,Ae=!0;break e;case 4:q=a.stateNode.containerInfo,Ae=!0;break e}a=a.return}if(q===null)throw Error(k(160));Sd(o,i,l),q=null,Ae=!1;var u=l.alternate;u!==null&&(u.return=null),l.return=null}catch(d){U(l,t,d)}}if(t.subtreeFlags&12854)for(t=t.child;t!==null;)xd(t,e),t=t.sibling}function xd(e,t){var{alternate:n,flags:r}=e;switch(e.tag){case 0:case 11:case 14:case 15:if(Te(t,e),Be(e),r&4){try{sr(3,e,e.return),No(3,e)}catch(_){U(e,e.return,_)}try{sr(5,e,e.return)}catch(_){U(e,e.return,_)}}break;case 1:Te(t,e),Be(e),r&512&&n!==null&&cn(n,n.return);break;case 5:if(Te(t,e),Be(e),r&512&&n!==null&&cn(n,n.return),e.flags&32){var l=e.stateNode;try{pr(l,"")}catch(_){U(e,e.return,_)}}if(r&4&&(l=e.stateNode,l!=null)){var o=e.memoizedProps,i=n!==null?n.memoizedProps:o,a=e.type,u=e.updateQueue;if(e.updateQueue=null,u!==null)try{a==="input"&&o.type==="radio"&&o.name!=null&&Us(l,o),zi(a,i);var d=zi(a,o);for(i=0;i<u.length;i+=2){var h=u[i],w=u[i+1];h==="style"?Gs(l,w):h==="dangerouslySetInnerHTML"?Ys(l,w):h==="children"?pr(l,w):pa(l,h,w,d)}switch(a){case"input":Ni(l,o);break;case"textarea":Qs(l,o);break;case"select":var v=l._wrapperState.wasMultiple;l._wrapperState.wasMultiple=!!o.multiple;var x=o.value;x!=null?fn(l,!!o.multiple,x,!1):v!==!!o.multiple&&(o.defaultValue!=null?fn(l,!!o.multiple,o.defaultValue,!0):fn(l,!!o.multiple,o.multiple?[]:"",!1))}l[xr]=o}catch(_){U(e,e.return,_)}}break;case 6:if(Te(t,e),Be(e),r&4){if(e.stateNode===null)throw Error(k(162));l=e.stateNode,o=e.memoizedProps;try{l.nodeValue=o}catch(_){U(e,e.return,_)}}break;case 3:if(Te(t,e),Be(e),r&4&&n!==null&&n.memoizedState.isDehydrated)try{gr(t.containerInfo)}catch(_){U(e,e.return,_)}break;case 4:Te(t,e),Be(e);break;case 13:Te(t,e),Be(e),l=e.child,l.flags&8192&&(o=l.memoizedState!==null,l.stateNode.isHidden=o,!o||l.alternate!==null&&l.alternate.memoizedState!==null||(Ka=K())),r&4&&Ts(e);break;case 22:if(h=n!==null&&n.memoizedState!==null,e.mode&1?(le=(d=le)||h,Te(t,e),le=d):Te(t,e),Be(e),r&8192){if(d=e.memoizedState!==null,(e.stateNode.isHidden=d)&&!h&&(e.mode&1)!==0)for(C=e,h=e.child;h!==null;){for(w=C=h;C!==null;){switch(v=C,x=v.child,v.tag){case 0:case 11:case 14:case 15:sr(4,v,v.return);break;case 1:cn(v,v.return);var N=v.stateNode;if(typeof N.componentWillUnmount==="function"){r=v,n=v.return;try{t=r,N.props=t.memoizedProps,N.state=t.memoizedState,N.componentWillUnmount()}catch(_){U(r,n,_)}}break;case 5:cn(v,v.return);break;case 22:if(v.memoizedState!==null){As(w);continue}}x!==null?(x.return=v,C=x):As(w)}h=h.sibling}e:for(h=null,w=e;;){if(w.tag===5){if(h===null){h=w;try{l=w.stateNode,d?(o=l.style,typeof o.setProperty==="function"?o.setProperty("display","none","important"):o.display="none"):(a=w.stateNode,u=w.memoizedProps.style,i=u!==void 0&&u!==null&&u.hasOwnProperty("display")?u.display:null,a.style.display=Xs("display",i))}catch(_){U(e,e.return,_)}}}else if(w.tag===6){if(h===null)try{w.stateNode.nodeValue=d?"":w.memoizedProps}catch(_){U(e,e.return,_)}}else if((w.tag!==22&&w.tag!==23||w.memoizedState===null||w===e)&&w.child!==null){w.child.return=w,w=w.child;continue}if(w===e)break e;for(;w.sibling===null;){if(w.return===null||w.return===e)break e;h===w&&(h=null),w=w.return}h===w&&(h=null),w.sibling.return=w.return,w=w.sibling}}break;case 19:Te(t,e),Be(e),r&4&&Ts(e);break;case 21:break;default:Te(t,e),Be(e)}}function Be(e){var t=e.flags;if(t&2){try{e:{for(var n=e.return;n!==null;){if(kd(n)){var r=n;break e}n=n.return}throw Error(k(160))}switch(r.tag){case 5:var l=r.stateNode;r.flags&32&&(pr(l,""),r.flags&=-33);var o=zs(e);ia(e,o,l);break;case 3:case 4:var i=r.stateNode.containerInfo,a=zs(e);oa(e,a,i);break;default:throw Error(k(161))}}catch(u){U(e,e.return,u)}e.flags&=-3}t&4096&&(e.flags&=-4097)}function Ih(e,t,n){C=e,Nd(e,t,n)}function Nd(e,t,n){for(var r=(e.mode&1)!==0;C!==null;){var l=C,o=l.child;if(l.tag===22&&r){var i=l.memoizedState!==null||Al;if(!i){var a=l.alternate,u=a!==null&&a.memoizedState!==null||le;a=Al;var d=le;if(Al=i,(le=u)&&!d)for(C=l;C!==null;)i=C,u=i.child,i.tag===22&&i.memoizedState!==null?Ds(l):u!==null?(u.return=i,C=u):Ds(l);for(;o!==null;)C=o,Nd(o,t,n),o=o.sibling;C=l,Al=a,le=d}Is(e,t,n)}else(l.subtreeFlags&8772)!==0&&o!==null?(o.return=l,C=o):Is(e,t,n)}}function Is(e){for(;C!==null;){var t=C;if((t.flags&8772)!==0){var n=t.alternate;try{if((t.flags&8772)!==0)switch(t.tag){case 0:case 11:case 15:le||No(5,t);break;case 1:var r=t.stateNode;if(t.flags&4&&!le)if(n===null)r.componentDidMount();else{var l=t.elementType===t.type?n.memoizedProps:Ie(t.type,n.memoizedProps);r.componentDidUpdate(l,n.memoizedState,r.__reactInternalSnapshotBeforeUpdate)}var o=t.updateQueue;o!==null&&ms(t,o,r);break;case 3:var i=t.updateQueue;if(i!==null){if(n=null,t.child!==null)switch(t.child.tag){case 5:n=t.child.stateNode;break;case 1:n=t.child.stateNode}ms(t,i,n)}break;case 5:var a=t.stateNode;if(n===null&&t.flags&4){n=a;var u=t.memoizedProps;switch(t.type){case"button":case"input":case"select":case"textarea":u.autoFocus&&n.focus();break;case"img":u.src&&(n.src=u.src)}}break;case 6:break;case 4:break;case 12:break;case 13:if(t.memoizedState===null){var d=t.alternate;if(d!==null){var h=d.memoizedState;if(h!==null){var w=h.dehydrated;w!==null&&gr(w)}}}break;case 19:case 17:case 21:case 22:case 23:case 25:break;default:throw Error(k(163))}le||t.flags&512&&la(t)}catch(v){U(t,t.return,v)}}if(t===e){C=null;break}if(n=t.sibling,n!==null){n.return=t.return,C=n;break}C=t.return}}function As(e){for(;C!==null;){var t=C;if(t===e){C=null;break}var n=t.sibling;if(n!==null){n.return=t.return,C=n;break}C=t.return}}function Ds(e){for(;C!==null;){var t=C;try{switch(t.tag){case 0:case 11:case 15:var n=t.return;try{No(4,t)}catch(u){U(t,n,u)}break;case 1:var r=t.stateNode;if(typeof r.componentDidMount==="function"){var l=t.return;try{r.componentDidMount()}catch(u){U(t,l,u)}}var o=t.return;try{la(t)}catch(u){U(t,o,u)}break;case 5:var i=t.return;try{la(t)}catch(u){U(t,i,u)}}}catch(u){U(t,t.return,u)}if(t===e){C=null;break}var a=t.sibling;if(a!==null){a.return=t.return,C=a;break}C=t.return}}function ue(){return(O&6)!==0?K():$l!==-1?$l:$l=K()}function gt(e){if((e.mode&1)===0)return 1;if((O&2)!==0&&j!==0)return j&-j;if(mh.transition!==null)return Wl===0&&(Wl=ac()),Wl;if(e=M,e!==0)return e;return e=window.event,e=e===void 0?16:mc(e.type),e}function Me(e,t,n,r){if(50<dr)throw dr=0,ua=null,Error(k(185));if(Tr(e,n,r),(O&2)===0||e!==J)e===J&&((O&2)===0&&(Eo|=n),G===4&&ut(e,j)),me(e,r),n===1&&O===0&&(t.mode&1)===0&&(En=K()+500,ko&&Nt())}function me(e,t){var n=e.callbackNode;vm(e,t);var r=Xl(e,e===J?j:0);if(r===0)n!==null&&Wu(n),e.callbackNode=null,e.callbackPriority=0;else if(t=r&-r,e.callbackPriority!==t){if(n!=null&&Wu(n),t===1)e.tag===0?ph(Os.bind(null,e)):Oc(Os.bind(null,e)),sh(function(){(O&6)===0&&Nt()}),n=null;else{switch(uc(r)){case 1:n=ya;break;case 4:n=oc;break;case 16:n=Yl;break;case 536870912:n=ic;break;default:n=Yl}n=Ad(n,Ed.bind(null,e))}e.callbackPriority=t,e.callbackNode=n}}function Ed(e,t){if($l=-1,Wl=0,(O&6)!==0)throw Error(k(327));var n=e.callbackNode;if(gn()&&e.callbackNode!==n)return null;var r=Xl(e,e===J?j:0);if(r===0)return null;if((r&30)!==0||(r&e.expiredLanes)!==0||t)t=po(e,r);else{t=r;var l=O;O|=2;var o=_d();if(J!==e||j!==t)Qe=null,En=K()+500,Rt(e,t);do try{Mh();break}catch(a){Cd(e,a)}while(1);Aa(),so.current=o,O=l,Y!==null?t=0:(J=null,j=0,t=G)}if(t!==0){if(t===2&&(l=Oi(e),l!==0&&(r=l,t=sa(e,l))),t===1)throw n=zr,Rt(e,0),ut(e,r),me(e,K()),n;if(t===6)ut(e,r);else{if(l=e.current.alternate,(r&30)===0&&!Dh(l)&&(t=po(e,r),t===2&&(o=Oi(e),o!==0&&(r=o,t=sa(e,o))),t===1))throw n=zr,Rt(e,0),ut(e,r),me(e,K()),n;switch(e.finishedWork=l,e.finishedLanes=r,t){case 0:case 1:throw Error(k(345));case 2:Dt(e,ce,Qe);break;case 3:if(ut(e,r),(r&130023424)===r&&(t=Ka+500-K(),10<t)){if(Xl(e,0)!==0)break;if(l=e.suspendedLanes,(l&r)!==r){ue(),e.pingedLanes|=e.suspendedLanes&l;break}e.timeoutHandle=Hi(Dt.bind(null,e,ce,Qe),t);break}Dt(e,ce,Qe);break;case 4:if(ut(e,r),(r&4194240)===r)break;t=e.eventTimes;for(l=-1;0<r;){var i=31-Oe(r);o=1<<i,i=t[i],i>l&&(l=i),r&=~o}if(r=l,r=K()-r,r=(120>r?120:480>r?480:1080>r?1080:1920>r?1920:3000>r?3000:4320>r?4320:1960*Ah(r/1960))-r,10<r){e.timeoutHandle=Hi(Dt.bind(null,e,ce,Qe),r);break}Dt(e,ce,Qe);break;case 5:Dt(e,ce,Qe);break;default:throw Error(k(329))}}}return me(e,K()),e.callbackNode===n?Ed.bind(null,e):null}function sa(e,t){var n=cr;return e.current.memoizedState.isDehydrated&&(Rt(e,t).flags|=256),e=po(e,t),e!==2&&(t=ce,ce=n,t!==null&&ca(t)),e}function ca(e){ce===null?ce=e:ce.push.apply(ce,e)}function Dh(e){for(var t=e;;){if(t.flags&16384){var n=t.updateQueue;if(n!==null&&(n=n.stores,n!==null))for(var r=0;r<n.length;r++){var l=n[r],o=l.getSnapshot;l=l.value;try{if(!Fe(o(),l))return!1}catch(i){return!1}}}if(n=t.child,t.subtreeFlags&16384&&n!==null)n.return=t,t=n;else{if(t===e)break;for(;t.sibling===null;){if(t.return===null||t.return===e)return!0;t=t.return}t.sibling.return=t.return,t=t.sibling}}return!0}function ut(e,t){t&=~Qa,t&=~Eo,e.suspendedLanes|=t,e.pingedLanes&=~t;for(e=e.expirationTimes;0<t;){var n=31-Oe(t),r=1<<n;e[n]=-1,t&=~r}}function Os(e){if((O&6)!==0)throw Error(k(327));gn();var t=Xl(e,0);if((t&1)===0)return me(e,K()),null;var n=po(e,t);if(e.tag!==0&&n===2){var r=Oi(e);r!==0&&(t=r,n=sa(e,r))}if(n===1)throw n=zr,Rt(e,0),ut(e,t),me(e,K()),n;if(n===6)throw Error(k(345));return e.finishedWork=e.current.alternate,e.finishedLanes=t,Dt(e,ce,Qe),me(e,K()),null}function Ya(e,t){var n=O;O|=1;try{return e(t)}finally{O=n,O===0&&(En=K()+500,ko&&Nt())}}function Wt(e){ct!==null&&ct.tag===0&&(O&6)===0&&gn();var t=O;O|=1;var n=Ce.transition,r=M;try{if(Ce.transition=null,M=1,e)return e()}finally{M=r,Ce.transition=n,O=t,(O&6)===0&&Nt()}}function Xa(){ge=dn.current,B(dn)}function Rt(e,t){e.finishedWork=null,e.finishedLanes=0;var n=e.timeoutHandle;if(n!==-1&&(e.timeoutHandle=-1,uh(n)),Y!==null)for(n=Y.return;n!==null;){var r=n;switch(za(r),r.tag){case 1:r=r.type.childContextTypes,r!==null&&r!==void 0&&jl();break;case 3:xn(),B(fe),B(oe),ba();break;case 5:Ra(r);break;case 4:xn();break;case 13:B($);break;case 19:B($);break;case 10:Da(r.type._context);break;case 22:case 23:Xa()}n=n.return}if(J=e,Y=e=yt(e.current,null),j=ge=t,G=0,zr=null,Qa=Eo=$t=0,ce=cr=null,Mt!==null){for(t=0;t<Mt.length;t++)if(n=Mt[t],r=n.interleaved,r!==null){n.interleaved=null;var l=r.next,o=n.pending;if(o!==null){var i=o.next;o.next=l,r.next=i}n.pending=r}Mt=null}return e}function Cd(e,t){do{var n=Y;try{if(Aa(),Bl.current=uo,ao){for(var r=W.memoizedState;r!==null;){var l=r.queue;l!==null&&(l.pending=null),r=r.next}ao=!1}if(Vt=0,Z=X=W=null,ur=!1,Cr=0,Ua.current=null,n===null||n.return===null){G=1,zr=t,Y=null;break}e:{var o=e,i=n.return,a=n,u=t;if(t=j,a.flags|=32768,u!==null&&typeof u==="object"&&typeof u.then==="function"){var d=u,h=a,w=h.tag;if((h.mode&1)===0&&(w===0||w===11||w===15)){var v=h.alternate;v?(h.updateQueue=v.updateQueue,h.memoizedState=v.memoizedState,h.lanes=v.lanes):(h.updateQueue=null,h.memoizedState=null)}var x=ks(i);if(x!==null){x.flags&=-257,Ss(x,i,a,o,t),x.mode&1&&ws(o,d,t),t=x,u=d;var N=t.updateQueue;if(N===null){var _=new Set;_.add(u),t.updateQueue=_}else N.add(u);break e}else{if((t&1)===0){ws(o,d,t),Ga();break e}u=Error(k(426))}}else if(L&&a.mode&1){var R=ks(i);if(R!==null){(R.flags&65536)===0&&(R.flags|=256),Ss(R,i,a,o,t),Ta(Nn(u,a));break e}}o=u=Nn(u,a),G!==4&&(G=2),cr===null?cr=[o]:cr.push(o),o=i;do{switch(o.tag){case 3:o.flags|=65536,t&=-t,o.lanes|=t;var f=ud(o,u,t);ps(o,f);break e;case 1:a=u;var{type:s,stateNode:p}=o;if((o.flags&128)===0&&(typeof s.getDerivedStateFromError==="function"||p!==null&&typeof p.componentDidCatch==="function"&&(vt===null||!vt.has(p)))){o.flags|=65536,t&=-t,o.lanes|=t;var g=sd(o,a,t);ps(o,g);break e}}o=o.return}while(o!==null)}zd(n)}catch(E){t=E,Y===n&&n!==null&&(Y=n=n.return);continue}break}while(1)}function _d(){var e=so.current;return so.current=uo,e===null?uo:e}function Ga(){if(G===0||G===3||G===2)G=4;J===null||($t&268435455)===0&&(Eo&268435455)===0||ut(J,j)}function po(e,t){var n=O;O|=2;var r=_d();if(J!==e||j!==t)Qe=null,Rt(e,t);do try{Oh();break}catch(l){Cd(e,l)}while(1);if(Aa(),O=n,so.current=r,Y!==null)throw Error(k(261));return J=null,j=0,G}function Oh(){for(;Y!==null;)Pd(Y)}function Mh(){for(;Y!==null&&!am();)Pd(Y)}function Pd(e){var t=Id(e.alternate,e,ge);e.memoizedProps=e.pendingProps,t===null?zd(e):Y=t,Ua.current=null}function zd(e){var t=e;do{var n=t.alternate;if(e=t.return,(t.flags&32768)===0){if(n=_h(n,t,ge),n!==null){Y=n;return}}else{if(n=Ph(n,t),n!==null){n.flags&=32767,Y=n;return}if(e!==null)e.flags|=32768,e.subtreeFlags=0,e.deletions=null;else{G=6,Y=null;return}}if(t=t.sibling,t!==null){Y=t;return}Y=t=e}while(t!==null);G===0&&(G=5)}function Dt(e,t,n){var r=M,l=Ce.transition;try{Ce.transition=null,M=1,Fh(e,t,n,r)}finally{Ce.transition=l,M=r}return null}function Fh(e,t,n,r){do gn();while(ct!==null);if((O&6)!==0)throw Error(k(327));n=e.finishedWork;var l=e.finishedLanes;if(n===null)return null;if(e.finishedWork=null,e.finishedLanes=0,n===e.current)throw Error(k(177));e.callbackNode=null,e.callbackPriority=0;var o=n.lanes|n.childLanes;if(gm(e,o),e===J&&(Y=J=null,j=0),(n.subtreeFlags&2064)===0&&(n.flags&2064)===0||Dl||(Dl=!0,Ad(Yl,function(){return gn(),null})),o=(n.flags&15990)!==0,(n.subtreeFlags&15990)!==0||o){o=Ce.transition,Ce.transition=null;var i=M;M=1;var a=O;O|=4,Ua.current=null,Th(e,n),xd(n,e),rh($i),Gl=!!Vi,$i=Vi=null,e.current=n,Ih(n,e,l),um(),O=a,M=i,Ce.transition=o}else e.current=n;if(Dl&&(Dl=!1,ct=e,fo=l),o=e.pendingLanes,o===0&&(vt=null),dm(n.stateNode,r),me(e,K()),t!==null)for(r=e.onRecoverableError,n=0;n<t.length;n++)l=t[n],r(l.value,{componentStack:l.stack,digest:l.digest});if(co)throw co=!1,e=aa,aa=null,e;return(fo&1)!==0&&e.tag!==0&&gn(),o=e.pendingLanes,(o&1)!==0?e===ua?dr++:(dr=0,ua=e):dr=0,Nt(),null}function gn(){if(ct!==null){var e=uc(fo),t=Ce.transition,n=M;try{if(Ce.transition=null,M=16>e?16:e,ct===null)var r=!1;else{if(e=ct,ct=null,fo=0,(O&6)!==0)throw Error(k(331));var l=O;O|=4;for(C=e.current;C!==null;){var o=C,i=o.child;if((C.flags&16)!==0){var a=o.deletions;if(a!==null){for(var u=0;u<a.length;u++){var d=a[u];for(C=d;C!==null;){var h=C;switch(h.tag){case 0:case 11:case 15:sr(8,h,o)}var w=h.child;if(w!==null)w.return=h,C=w;else for(;C!==null;){h=C;var{sibling:v,return:x}=h;if(wd(h),h===d){C=null;break}if(v!==null){v.return=x,C=v;break}C=x}}}var N=o.alternate;if(N!==null){var _=N.child;if(_!==null){N.child=null;do{var R=_.sibling;_.sibling=null,_=R}while(_!==null)}}C=o}}if((o.subtreeFlags&2064)!==0&&i!==null)i.return=o,C=i;else e:for(;C!==null;){if(o=C,(o.flags&2048)!==0)switch(o.tag){case 0:case 11:case 15:sr(9,o,o.return)}var f=o.sibling;if(f!==null){f.return=o.return,C=f;break e}C=o.return}}var s=e.current;for(C=s;C!==null;){i=C;var p=i.child;if((i.subtreeFlags&2064)!==0&&p!==null)p.return=i,C=p;else e:for(i=s;C!==null;){if(a=C,(a.flags&2048)!==0)try{switch(a.tag){case 0:case 11:case 15:No(9,a)}}catch(E){U(a,a.return,E)}if(a===i){C=null;break e}var g=a.sibling;if(g!==null){g.return=a.return,C=g;break e}C=a.return}}if(O=l,Nt(),$e&&typeof $e.onPostCommitFiberRoot==="function")try{$e.onPostCommitFiberRoot(ho,e)}catch(E){}r=!0}return r}finally{M=n,Ce.transition=t}}return!1}function Ms(e,t,n){t=Nn(n,t),t=ud(e,t,1),e=ht(e,t,1),t=ue(),e!==null&&(Tr(e,1,t),me(e,t))}function U(e,t,n){if(e.tag===3)Ms(e,e,n);else for(;t!==null;){if(t.tag===3){Ms(t,e,n);break}else if(t.tag===1){var r=t.stateNode;if(typeof t.type.getDerivedStateFromError==="function"||typeof r.componentDidCatch==="function"&&(vt===null||!vt.has(r))){e=Nn(n,e),e=sd(t,e,1),t=ht(t,e,1),e=ue(),t!==null&&(Tr(t,1,e),me(t,e));break}}t=t.return}}function Rh(e,t,n){var r=e.pingCache;r!==null&&r.delete(t),t=ue(),e.pingedLanes|=e.suspendedLanes&n,J===e&&(j&n)===n&&(G===4||G===3&&(j&130023424)===j&&500>K()-Ka?Rt(e,0):Qa|=n),me(e,t)}function Td(e,t){t===0&&((e.mode&1)===0?t=1:(t=xl,xl<<=1,(xl&130023424)===0&&(xl=4194304)));var n=ue();e=qe(e,t),e!==null&&(Tr(e,t,n),me(e,n))}function bh(e){var t=e.memoizedState,n=0;t!==null&&(n=t.retryLane),Td(e,n)}function Bh(e,t){var n=0;switch(e.tag){case 13:var{stateNode:r,memoizedState:l}=e;l!==null&&(n=l.retryLane);break;case 19:r=e.stateNode;break;default:throw Error(k(314))}r!==null&&r.delete(t),Td(e,n)}function Ad(e,t){return lc(e,t)}function Lh(e,t,n,r){this.tag=e,this.key=n,this.sibling=this.child=this.return=this.stateNode=this.type=this.elementType=null,this.index=0,this.ref=null,this.pendingProps=t,this.dependencies=this.memoizedState=this.updateQueue=this.memoizedProps=null,this.mode=r,this.subtreeFlags=this.flags=0,this.deletions=null,this.childLanes=this.lanes=0,this.alternate=null}function Ee(e,t,n,r){return new Lh(e,t,n,r)}function Za(e){return e=e.prototype,!(!e||!e.isReactComponent)}function Vh(e){if(typeof e==="function")return Za(e)?1:0;if(e!==void 0&&e!==null){if(e=e.$$typeof,e===ha)return 11;if(e===va)return 14}return 2}function yt(e,t){var n=e.alternate;return n===null?(n=Ee(e.tag,t,e.key,e.mode),n.elementType=e.elementType,n.type=e.type,n.stateNode=e.stateNode,n.alternate=e,e.alternate=n):(n.pendingProps=t,n.type=e.type,n.flags=0,n.subtreeFlags=0,n.deletions=null),n.flags=e.flags&14680064,n.childLanes=e.childLanes,n.lanes=e.lanes,n.child=e.child,n.memoizedProps=e.memoizedProps,n.memoizedState=e.memoizedState,n.updateQueue=e.updateQueue,t=e.dependencies,n.dependencies=t===null?null:{lanes:t.lanes,firstContext:t.firstContext},n.sibling=e.sibling,n.index=e.index,n.ref=e.ref,n}function Hl(e,t,n,r,l,o){var i=2;if(r=e,typeof e==="function")Za(e)&&(i=1);else if(typeof e==="string")i=5;else e:switch(e){case en:return bt(n.children,l,o,t);case ma:i=8,l|=8;break;case yi:return e=Ee(12,n,t,l|2),e.elementType=yi,e.lanes=o,e;case wi:return e=Ee(13,n,t,l),e.elementType=wi,e.lanes=o,e;case ki:return e=Ee(19,n,t,l),e.elementType=ki,e.lanes=o,e;case $s:return Co(n,l,o,t);default:if(typeof e==="object"&&e!==null)switch(e.$$typeof){case Ls:i=10;break e;case Vs:i=9;break e;case ha:i=11;break e;case va:i=14;break e;case ot:i=16,r=null;break e}throw Error(k(130,e==null?e:typeof e,""))}return t=Ee(i,n,t,l),t.elementType=e,t.type=r,t.lanes=o,t}function bt(e,t,n,r){return e=Ee(7,e,r,t),e.lanes=n,e}function Co(e,t,n,r){return e=Ee(22,e,r,t),e.elementType=$s,e.lanes=n,e.stateNode={isHidden:!1},e}function hi(e,t,n){return e=Ee(6,e,null,t),e.lanes=n,e}function vi(e,t,n){return t=Ee(4,e.children!==null?e.children:[],e.key,t),t.lanes=n,t.stateNode={containerInfo:e.containerInfo,pendingChildren:null,implementation:e.implementation},t}function $h(e,t,n,r,l){this.tag=t,this.containerInfo=e,this.finishedWork=this.pingCache=this.current=this.pendingChildren=null,this.timeoutHandle=-1,this.callbackNode=this.pendingContext=this.context=null,this.callbackPriority=0,this.eventTimes=ei(0),this.expirationTimes=ei(-1),this.entangledLanes=this.finishedLanes=this.mutableReadLanes=this.expiredLanes=this.pingedLanes=this.suspendedLanes=this.pendingLanes=0,this.entanglements=ei(0),this.identifierPrefix=r,this.onRecoverableError=l,this.mutableSourceEagerHydrationData=null}function Ja(e,t,n,r,l,o,i,a,u){return e=new $h(e,t,n,a,u),t===1?(t=1,o===!0&&(t|=8)):t=0,o=Ee(3,null,null,t),e.current=o,o.stateNode=e,o.memoizedState={element:r,isDehydrated:n,cache:null,transitions:null,pendingSuspenseBoundaries:null},Ma(o),e}function Wh(e,t,n){var r=3<arguments.length&&arguments[3]!==void 0?arguments[3]:null;return{$$typeof:jt,key:r==null?null:""+r,children:e,containerInfo:t,implementation:n}}function Dd(e){if(!e)return kt;e=e._reactInternals;e:{if(Ut(e)!==e||e.tag!==1)throw Error(k(170));var t=e;do{switch(t.tag){case 3:t=t.stateNode.context;break e;case 1:if(pe(t.type)){t=t.stateNode.__reactInternalMemoizedMergedChildContext;break e}}t=t.return}while(t!==null);throw Error(k(171))}if(e.tag===1){var n=e.type;if(pe(n))return Dc(e,n,t)}return t}function Od(e,t,n,r,l,o,i,a,u){return e=Ja(n,r,!0,e,l,o,i,a,u),e.context=Dd(null),n=e.current,r=ue(),l=gt(n),o=Ge(r,l),o.callback=t!==void 0&&t!==null?t:null,ht(n,o,l),e.current.lanes=l,Tr(e,l,r),me(e,r),e}function _o(e,t,n,r){var l=t.current,o=ue(),i=gt(l);return n=Dd(n),t.context===null?t.context=n:t.pendingContext=n,t=Ge(o,i),t.payload={element:e},r=r===void 0?null:r,r!==null&&(t.callback=r),e=ht(l,t,i),e!==null&&(Me(e,l,i,o),bl(e,l,i)),i}function mo(e){if(e=e.current,!e.child)return null;switch(e.child.tag){case 5:return e.child.stateNode;default:return e.child.stateNode}}function Fs(e,t){if(e=e.memoizedState,e!==null&&e.dehydrated!==null){var n=e.retryLane;e.retryLane=n!==0&&n<t?n:t}}function qa(e,t){Fs(e,t),(e=e.alternate)&&Fs(e,t)}function Hh(){return null}function ja(e){this._internalRoot=e}function Po(e){this._internalRoot=e}function eu(e){return!(!e||e.nodeType!==1&&e.nodeType!==9&&e.nodeType!==11)}function zo(e){return!(!e||e.nodeType!==1&&e.nodeType!==9&&e.nodeType!==11&&(e.nodeType!==8||e.nodeValue!==" react-mount-point-unstable "))}function Rs(){}function Uh(e,t,n,r,l){if(l){if(typeof r==="function"){var o=r;r=function(){var d=mo(i);o.call(d)}}var i=Od(t,r,e,0,null,!1,!1,"",Rs);return e._reactRootContainer=i,e[Je]=i.current,kr(e.nodeType===8?e.parentNode:e),Wt(),i}for(;l=e.lastChild;)e.removeChild(l);if(typeof r==="function"){var a=r;r=function(){var d=mo(u);a.call(d)}}var u=Ja(e,0,!1,null,null,!1,!1,"",Rs);return e._reactRootContainer=u,e[Je]=u.current,kr(e.nodeType===8?e.parentNode:e),Wt(function(){_o(t,u,n,r)}),u}function To(e,t,n,r,l){var o=n._reactRootContainer;if(o){var i=o;if(typeof l==="function"){var a=l;l=function(){var u=mo(i);a.call(u)}}_o(t,i,e,l)}else i=Uh(n,t,e,l,r);return mo(i)}var bs,V,Bs,fr,Ze,gi,Yp,Ou,Mu,ee,da,et,yl,jt,en,ma,yi,Ls,Vs,ha,wi,ki,va,ot,$s,Fu,H,Zo,Jo=!1,Zn,kl,Ys,rr,em,tm,Ti=null,Ii=null,pn=null,mn=null,jo=!1,Ai=!1,It,lr=!1,Ql=null,Kl=!1,Di=null,rm,lc,Wu,am,um,K,sm,ya,oc,Yl,cm,ic,ho=null,$e=null,Oe,fm,pm,Sl=64,xl=4194304,M=0,sc,ka,cc,dc,fc,Mi=!1,Nl,dt=null,ft=null,pt=null,hr,vr,at,ym,hn,Gl=!0,Zl=null,st=null,xa=null,Ml=null,Cn,Na,Ir,Nm,ti,ni,Qn,vo,Ku,Em,Cm,_m,ri,Pm,zm,Tm,Im,Am,Yu,Dm,Om,Mm,Rm,bm,Bm,Xu,Lm,Vm,$m,Wm,Hm,Um,Qm,Ca,or=null,Km,vc,Gu,Zu=!1,tn=!1,Gm,ir=null,yr=null,kc=!1,qn,jn,Rl,Fe,lh,nn=null,Ri=null,ar=null,bi=!1,rn,li,Ec,Cc,_c,Pc,zc,Tc,ns,tr,Bi,Li,er,nr,oh,_l,ih,ah,Vi=null,$i=null,Hi,uh,is,sh,_n,Ve,xr,Je,Ui,dh,fh,Qi,on=-1,kt,oe,fe,Bt,Ke=null,ko=!1,ui=!1,an,un=0,to=null,no=0,xe,Ne=0,Lt=null,Ye=1,Xe="",we=null,ye=null,L=!1,De=null,mh,Sn,Bc,ro,lo=null,sn=null,Ia=null,Mt=null,it=!1,Dr,We,Nr,Er,$,si,Bl,ci,Vt=0,W=null,X=null,Z=null,ao=!1,ur=!1,Cr=0,hh=0,uo,wh,kh,Sh,xo,xh,Nh,de=!1,ea,vd,na,gd,yd,Al=!1,le=!1,zh,C=null,Ps=!1,q=null,Ae=!1,Ah,so,Ua,Ce,O=0,J=null,Y=null,j=0,ge=0,dn,G=0,zr=null,$t=0,Eo=0,Qa=0,cr=null,ce=null,Ka=0,En=1/0,Qe=null,co=!1,aa=null,vt=null,Dl=!1,ct=null,fo=0,dr=0,ua=null,$l=-1,Wl=0,Id,Md,Qh,Xn,Kh,qt,Fd,Rd=function(e,t){var n=2<arguments.length&&arguments[2]!==void 0?arguments[2]:null;if(!eu(t))throw Error(k(200));return Wh(e,t,null,n)},bd=function(e,t){if(!eu(e))throw Error(k(299));var n=!1,r="",l=Md;return t!==null&&t!==void 0&&(t.unstable_strictMode===!0&&(n=!0),t.identifierPrefix!==void 0&&(r=t.identifierPrefix),t.onRecoverableError!==void 0&&(l=t.onRecoverableError)),t=Ja(e,1,!1,null,null,n,!1,r,l),e[Je]=t.current,kr(e.nodeType===8?e.parentNode:e),new ja(t)},Bd=function(e){if(e==null)return null;if(e.nodeType===1)return e;var t=e._reactInternals;if(t===void 0){if(typeof e.render==="function")throw Error(k(188));throw e=Object.keys(e).join(","),Error(k(268,e))}return e=nc(t),e=e===null?null:e.stateNode,e},Ld=function(e){return Wt(e)},Vd=function(e,t,n){if(!zo(t))throw Error(k(200));return To(null,e,t,!0,n)},$d=function(e,t,n){if(!eu(e))throw Error(k(405));var r=n!=null&&n.hydratedSources||null,l=!1,o="",i=Md;if(n!==null&&n!==void 0&&(n.unstable_strictMode===!0&&(l=!0),n.identifierPrefix!==void 0&&(o=n.identifierPrefix),n.onRecoverableError!==void 0&&(i=n.onRecoverableError)),t=Od(t,null,e,1,n!=null?n:null,l,!1,o,i),e[Je]=t.current,kr(e),r)for(e=0;e<r.length;e++)n=r[e],l=n._getVersion,l=l(n._source),t.mutableSourceEagerHydrationData==null?t.mutableSourceEagerHydrationData=[n,l]:t.mutableSourceEagerHydrationData.push(n,l);return new Po(t)},Wd=function(e,t,n){if(!zo(t))throw Error(k(200));return To(null,e,t,!1,n)},Hd=function(e){if(!zo(e))throw Error(k(40));return e._reactRootContainer?(Wt(function(){To(null,null,e,!1,function(){e._reactRootContainer=null,e[Je]=null})}),!0):!1},Ud,Qd=function(e,t,n,r){if(!zo(n))throw Error(k(200));if(e==null||e._reactInternals===void 0)throw Error(k(38));return To(e,t,n,!1,r)},Kd="18.3.1-next-f1338f8080-20240426";var Yd=zf(()=>{bs=Ue(zt(),1),V=Ue(Du(),1);Bs=new Set,fr={};Ze=!(typeof window>"u"||typeof window.document>"u"||typeof window.document.createElement>"u"),gi=Object.prototype.hasOwnProperty,Yp=/^[:A-Z_a-z\u00C0-\u00D6\u00D8-\u00F6\u00F8-\u02FF\u0370-\u037D\u037F-\u1FFF\u200C-\u200D\u2070-\u218F\u2C00-\u2FEF\u3001-\uD7FF\uF900-\uFDCF\uFDF0-\uFFFD][:A-Z_a-z\u00C0-\u00D6\u00D8-\u00F6\u00F8-\u02FF\u0370-\u037D\u037F-\u1FFF\u200C-\u200D\u2070-\u218F\u2C00-\u2FEF\u3001-\uD7FF\uF900-\uFDCF\uFDF0-\uFFFD\-.0-9\u00B7\u0300-\u036F\u203F-\u2040]*$/,Ou={},Mu={};ee={};"children dangerouslySetInnerHTML defaultValue defaultChecked innerHTML suppressContentEditableWarning suppressHydrationWarning style".split(" ").forEach(function(e){ee[e]=new se(e,0,!1,e,null,!1,!1)});[["acceptCharset","accept-charset"],["className","class"],["htmlFor","for"],["httpEquiv","http-equiv"]].forEach(function(e){var t=e[0];ee[t]=new se(t,1,!1,e[1],null,!1,!1)});["contentEditable","draggable","spellCheck","value"].forEach(function(e){ee[e]=new se(e,2,!1,e.toLowerCase(),null,!1,!1)});["autoReverse","externalResourcesRequired","focusable","preserveAlpha"].forEach(function(e){ee[e]=new se(e,2,!1,e,null,!1,!1)});"allowFullScreen async autoFocus autoPlay controls default defer disabled disablePictureInPicture disableRemotePlayback formNoValidate hidden loop noModule noValidate open playsInline readOnly required reversed scoped seamless itemScope".split(" ").forEach(function(e){ee[e]=new se(e,3,!1,e.toLowerCase(),null,!1,!1)});["checked","multiple","muted","selected"].forEach(function(e){ee[e]=new se(e,3,!0,e,null,!1,!1)});["capture","download"].forEach(function(e){ee[e]=new se(e,4,!1,e,null,!1,!1)});["cols","rows","size","span"].forEach(function(e){ee[e]=new se(e,6,!1,e,null,!1,!1)});["rowSpan","start"].forEach(function(e){ee[e]=new se(e,5,!1,e.toLowerCase(),null,!1,!1)});da=/[\-:]([a-z])/g;"accent-height alignment-baseline arabic-form baseline-shift cap-height clip-path clip-rule color-interpolation color-interpolation-filters color-profile color-rendering dominant-baseline enable-background fill-opacity fill-rule flood-color flood-opacity font-family font-size font-size-adjust font-stretch font-style font-variant font-weight glyph-name glyph-orientation-horizontal glyph-orientation-vertical horiz-adv-x horiz-origin-x image-rendering letter-spacing lighting-color marker-end marker-mid marker-start overline-position overline-thickness paint-order panose-1 pointer-events rendering-intent shape-rendering stop-color stop-opacity strikethrough-position strikethrough-thickness stroke-dasharray stroke-dashoffset stroke-linecap stroke-linejoin stroke-miterlimit stroke-opacity stroke-width text-anchor text-decoration text-rendering underline-position underline-thickness unicode-bidi unicode-range units-per-em v-alphabetic v-hanging v-ideographic v-mathematical vector-effect vert-adv-y vert-origin-x vert-origin-y word-spacing writing-mode xmlns:xlink x-height".split(" ").forEach(function(e){var t=e.replace(da,fa);ee[t]=new se(t,1,!1,e,null,!1,!1)});"xlink:actuate xlink:arcrole xlink:role xlink:show xlink:title xlink:type".split(" ").forEach(function(e){var t=e.replace(da,fa);ee[t]=new se(t,1,!1,e,"http://www.w3.org/1999/xlink",!1,!1)});["xml:base","xml:lang","xml:space"].forEach(function(e){var t=e.replace(da,fa);ee[t]=new se(t,1,!1,e,"http://www.w3.org/XML/1998/namespace",!1,!1)});["tabIndex","crossOrigin"].forEach(function(e){ee[e]=new se(e,1,!1,e.toLowerCase(),null,!1,!1)});ee.xlinkHref=new se("xlinkHref",1,!1,"xlink:href","http://www.w3.org/1999/xlink",!0,!1);["src","href","action","formAction"].forEach(function(e){ee[e]=new se(e,1,!1,e.toLowerCase(),null,!0,!0)});et=bs.__SECRET_INTERNALS_DO_NOT_USE_OR_YOU_WILL_BE_FIRED,yl=Symbol.for("react.element"),jt=Symbol.for("react.portal"),en=Symbol.for("react.fragment"),ma=Symbol.for("react.strict_mode"),yi=Symbol.for("react.profiler"),Ls=Symbol.for("react.provider"),Vs=Symbol.for("react.context"),ha=Symbol.for("react.forward_ref"),wi=Symbol.for("react.suspense"),ki=Symbol.for("react.suspense_list"),va=Symbol.for("react.memo"),ot=Symbol.for("react.lazy"),$s=Symbol.for("react.offscreen"),Fu=Symbol.iterator;H=Object.assign;Zn=Array.isArray;Ys=function(e){return typeof MSApp<"u"&&MSApp.execUnsafeLocalFunction?function(t,n,r,l){MSApp.execUnsafeLocalFunction(function(){return e(t,n,r,l)})}:e}(function(e,t){if(e.namespaceURI!=="http://www.w3.org/2000/svg"||"innerHTML"in e)e.innerHTML=t;else{kl=kl||document.createElement("div"),kl.innerHTML="<svg>"+t.valueOf().toString()+"</svg>";for(t=kl.firstChild;e.firstChild;)e.removeChild(e.firstChild);for(;t.firstChild;)e.appendChild(t.firstChild)}});rr={animationIterationCount:!0,aspectRatio:!0,borderImageOutset:!0,borderImageSlice:!0,borderImageWidth:!0,boxFlex:!0,boxFlexGroup:!0,boxOrdinalGroup:!0,columnCount:!0,columns:!0,flex:!0,flexGrow:!0,flexPositive:!0,flexShrink:!0,flexNegative:!0,flexOrder:!0,gridArea:!0,gridRow:!0,gridRowEnd:!0,gridRowSpan:!0,gridRowStart:!0,gridColumn:!0,gridColumnEnd:!0,gridColumnSpan:!0,gridColumnStart:!0,fontWeight:!0,lineClamp:!0,lineHeight:!0,opacity:!0,order:!0,orphans:!0,tabSize:!0,widows:!0,zIndex:!0,zoom:!0,fillOpacity:!0,floodOpacity:!0,stopOpacity:!0,strokeDasharray:!0,strokeDashoffset:!0,strokeMiterlimit:!0,strokeOpacity:!0,strokeWidth:!0},em=["Webkit","ms","Moz","O"];Object.keys(rr).forEach(function(e){em.forEach(function(t){t=t+e.charAt(0).toUpperCase()+e.substring(1),rr[t]=rr[e]})});tm=H({menuitem:!0},{area:!0,base:!0,br:!0,col:!0,embed:!0,hr:!0,img:!0,input:!0,keygen:!0,link:!0,meta:!0,param:!0,source:!0,track:!0,wbr:!0});if(Ze)try{It={},Object.defineProperty(It,"passive",{get:function(){Ai=!0}}),window.addEventListener("test",It,It),window.removeEventListener("test",It,It)}catch(e){Ai=!1}rm={onError:function(e){lr=!0,Ql=e}};lc=V.unstable_scheduleCallback,Wu=V.unstable_cancelCallback,am=V.unstable_shouldYield,um=V.unstable_requestPaint,K=V.unstable_now,sm=V.unstable_getCurrentPriorityLevel,ya=V.unstable_ImmediatePriority,oc=V.unstable_UserBlockingPriority,Yl=V.unstable_NormalPriority,cm=V.unstable_LowPriority,ic=V.unstable_IdlePriority;Oe=Math.clz32?Math.clz32:mm,fm=Math.log,pm=Math.LN2;Nl=[],hr=new Map,vr=new Map,at=[],ym="mousedown mouseup touchcancel touchend touchstart auxclick dblclick pointercancel pointerdown pointerup dragend dragstart drop compositionend compositionstart keydown keypress keyup input textInput copy cut paste click change contextmenu reset submit".split(" ");hn=et.ReactCurrentBatchConfig;Cn={eventPhase:0,bubbles:0,cancelable:0,timeStamp:function(e){return e.timeStamp||Date.now()},defaultPrevented:0,isTrusted:0},Na=ke(Cn),Ir=H({},Cn,{view:0,detail:0}),Nm=ke(Ir),vo=H({},Ir,{screenX:0,screenY:0,clientX:0,clientY:0,pageX:0,pageY:0,ctrlKey:0,shiftKey:0,altKey:0,metaKey:0,getModifierState:Ea,button:0,buttons:0,relatedTarget:function(e){return e.relatedTarget===void 0?e.fromElement===e.srcElement?e.toElement:e.fromElement:e.relatedTarget},movementX:function(e){if("movementX"in e)return e.movementX;return e!==Qn&&(Qn&&e.type==="mousemove"?(ti=e.screenX-Qn.screenX,ni=e.screenY-Qn.screenY):ni=ti=0,Qn=e),ti},movementY:function(e){return"movementY"in e?e.movementY:ni}}),Ku=ke(vo),Em=H({},vo,{dataTransfer:0}),Cm=ke(Em),_m=H({},Ir,{relatedTarget:0}),ri=ke(_m),Pm=H({},Cn,{animationName:0,elapsedTime:0,pseudoElement:0}),zm=ke(Pm),Tm=H({},Cn,{clipboardData:function(e){return"clipboardData"in e?e.clipboardData:window.clipboardData}}),Im=ke(Tm),Am=H({},Cn,{data:0}),Yu=ke(Am),Dm={Esc:"Escape",Spacebar:" ",Left:"ArrowLeft",Up:"ArrowUp",Right:"ArrowRight",Down:"ArrowDown",Del:"Delete",Win:"OS",Menu:"ContextMenu",Apps:"ContextMenu",Scroll:"ScrollLock",MozPrintableKey:"Unidentified"},Om={8:"Backspace",9:"Tab",12:"Clear",13:"Enter",16:"Shift",17:"Control",18:"Alt",19:"Pause",20:"CapsLock",27:"Escape",32:" ",33:"PageUp",34:"PageDown",35:"End",36:"Home",37:"ArrowLeft",38:"ArrowUp",39:"ArrowRight",40:"ArrowDown",45:"Insert",46:"Delete",112:"F1",113:"F2",114:"F3",115:"F4",116:"F5",117:"F6",118:"F7",119:"F8",120:"F9",121:"F10",122:"F11",123:"F12",144:"NumLock",145:"ScrollLock",224:"Meta"},Mm={Alt:"altKey",Control:"ctrlKey",Meta:"metaKey",Shift:"shiftKey"};Rm=H({},Ir,{key:function(e){if(e.key){var t=Dm[e.key]||e.key;if(t!=="Unidentified")return t}return e.type==="keypress"?(e=Fl(e),e===13?"Enter":String.fromCharCode(e)):e.type==="keydown"||e.type==="keyup"?Om[e.keyCode]||"Unidentified":""},code:0,location:0,ctrlKey:0,shiftKey:0,altKey:0,metaKey:0,repeat:0,locale:0,getModifierState:Ea,charCode:function(e){return e.type==="keypress"?Fl(e):0},keyCode:function(e){return e.type==="keydown"||e.type==="keyup"?e.keyCode:0},which:function(e){return e.type==="keypress"?Fl(e):e.type==="keydown"||e.type==="keyup"?e.keyCode:0}}),bm=ke(Rm),Bm=H({},vo,{pointerId:0,width:0,height:0,pressure:0,tangentialPressure:0,tiltX:0,tiltY:0,twist:0,pointerType:0,isPrimary:0}),Xu=ke(Bm),Lm=H({},Ir,{touches:0,targetTouches:0,changedTouches:0,altKey:0,metaKey:0,ctrlKey:0,shiftKey:0,getModifierState:Ea}),Vm=ke(Lm),$m=H({},Cn,{propertyName:0,elapsedTime:0,pseudoElement:0}),Wm=ke($m),Hm=H({},vo,{deltaX:function(e){return"deltaX"in e?e.deltaX:("wheelDeltaX"in e)?-e.wheelDeltaX:0},deltaY:function(e){return"deltaY"in e?e.deltaY:("wheelDeltaY"in e)?-e.wheelDeltaY:("wheelDelta"in e)?-e.wheelDelta:0},deltaZ:0,deltaMode:0}),Um=ke(Hm),Qm=[9,13,27,32],Ca=Ze&&"CompositionEvent"in window;Ze&&"documentMode"in document&&(or=document.documentMode);Km=Ze&&"TextEvent"in window&&!or,vc=Ze&&(!Ca||or&&8<or&&11>=or),Gu=String.fromCharCode(32);Gm={color:!0,date:!0,datetime:!0,"datetime-local":!0,email:!0,month:!0,number:!0,password:!0,range:!0,search:!0,tel:!0,text:!0,time:!0,url:!0,week:!0};if(Ze){if(Ze){if(jn="oninput"in document,!jn)Rl=document.createElement("div"),Rl.setAttribute("oninput","return;"),jn=typeof Rl.oninput==="function";qn=jn}else qn=!1;kc=qn&&(!document.documentMode||9<document.documentMode)}Fe=typeof Object.is==="function"?Object.is:nh;lh=Ze&&"documentMode"in document&&11>=document.documentMode;rn={animationend:Cl("Animation","AnimationEnd"),animationiteration:Cl("Animation","AnimationIteration"),animationstart:Cl("Animation","AnimationStart"),transitionend:Cl("Transition","TransitionEnd")},li={},Ec={};Ze&&(Ec=document.createElement("div").style,("AnimationEvent"in window)||(delete rn.animationend.animation,delete rn.animationiteration.animation,delete rn.animationstart.animation),("TransitionEvent"in window)||delete rn.transitionend.transition);Cc=yo("animationend"),_c=yo("animationiteration"),Pc=yo("animationstart"),zc=yo("transitionend"),Tc=new Map,ns="abort auxClick cancel canPlay canPlayThrough click close contextMenu copy cut drag dragEnd dragEnter dragExit dragLeave dragOver dragStart drop durationChange emptied encrypted ended error gotPointerCapture input invalid keyDown keyPress keyUp load loadedData loadedMetadata loadStart lostPointerCapture mouseDown mouseMove mouseOut mouseOver mouseUp paste pause play playing pointerCancel pointerDown pointerMove pointerOut pointerOver pointerUp progress rateChange reset resize seeked seeking stalled submit suspend timeUpdate touchCancel touchEnd touchStart volumeChange scroll toggle touchMove waiting wheel".split(" ");for(er=0;er<ns.length;er++)tr=ns[er],Bi=tr.toLowerCase(),Li=tr[0].toUpperCase()+tr.slice(1),St(Bi,"on"+Li);St(Cc,"onAnimationEnd");St(_c,"onAnimationIteration");St(Pc,"onAnimationStart");St("dblclick","onDoubleClick");St("focusin","onFocus");St("focusout","onBlur");St(zc,"onTransitionEnd");yn("onMouseEnter",["mouseout","mouseover"]);yn("onMouseLeave",["mouseout","mouseover"]);yn("onPointerEnter",["pointerout","pointerover"]);yn("onPointerLeave",["pointerout","pointerover"]);Ht("onChange","change click focusin focusout input keydown keyup selectionchange".split(" "));Ht("onSelect","focusout contextmenu dragend focusin keydown keyup mousedown mouseup selectionchange".split(" "));Ht("onBeforeInput",["compositionend","keypress","textInput","paste"]);Ht("onCompositionEnd","compositionend focusout keydown keypress keyup mousedown".split(" "));Ht("onCompositionStart","compositionstart focusout keydown keypress keyup mousedown".split(" "));Ht("onCompositionUpdate","compositionupdate focusout keydown keypress keyup mousedown".split(" "));nr="abort canplay canplaythrough durationchange emptied encrypted ended error loadeddata loadedmetadata loadstart pause play playing progress ratechange resize seeked seeking stalled suspend timeupdate volumechange waiting".split(" "),oh=new Set("cancel close invalid load scroll toggle".split(" ").concat(nr));_l="_reactListening"+Math.random().toString(36).slice(2);ih=/\r\n?/g,ah=/\u0000|\uFFFD/g;Hi=typeof setTimeout==="function"?setTimeout:void 0,uh=typeof clearTimeout==="function"?clearTimeout:void 0,is=typeof Promise==="function"?Promise:void 0,sh=typeof queueMicrotask==="function"?queueMicrotask:typeof is<"u"?function(e){return is.resolve(null).then(e).catch(ch)}:Hi;_n=Math.random().toString(36).slice(2),Ve="__reactFiber$"+_n,xr="__reactProps$"+_n,Je="__reactContainer$"+_n,Ui="__reactEvents$"+_n,dh="__reactListeners$"+_n,fh="__reactHandles$"+_n;Qi=[];kt={},oe=xt(kt),fe=xt(!1),Bt=kt;an=[],xe=[];mh=et.ReactCurrentBatchConfig;Sn=bc(!0),Bc=bc(!1),ro=xt(null);Dr={},We=xt(Dr),Nr=xt(Dr),Er=xt(Dr);$=xt(0);si=[];Bl=et.ReactCurrentDispatcher,ci=et.ReactCurrentBatchConfig;uo={readContext:_e,useCallback:ne,useContext:ne,useEffect:ne,useImperativeHandle:ne,useInsertionEffect:ne,useLayoutEffect:ne,useMemo:ne,useReducer:ne,useRef:ne,useState:ne,useDebugValue:ne,useDeferredValue:ne,useTransition:ne,useMutableSource:ne,useSyncExternalStore:ne,useId:ne,unstable_isNewReconciler:!1},wh={readContext:_e,useCallback:function(e,t){return Le().memoizedState=[e,t===void 0?null:t],e},useContext:_e,useEffect:vs,useImperativeHandle:function(e,t,n){return n=n!==null&&n!==void 0?n.concat([e]):null,Ll(4194308,4,qc.bind(null,t,e),n)},useLayoutEffect:function(e,t){return Ll(4194308,4,e,t)},useInsertionEffect:function(e,t){return Ll(4,2,e,t)},useMemo:function(e,t){var n=Le();return t=t===void 0?null:t,e=e(),n.memoizedState=[e,t],e},useReducer:function(e,t,n){var r=Le();return t=n!==void 0?n(t):t,r.memoizedState=r.baseState=t,e={pending:null,interleaved:null,lanes:0,dispatch:null,lastRenderedReducer:e,lastRenderedState:t},r.queue=e,e=e.dispatch=gh.bind(null,W,e),[r.memoizedState,e]},useRef:function(e){var t=Le();return e={current:e},t.memoizedState=e},useState:hs,useDebugValue:Wa,useDeferredValue:function(e){return Le().memoizedState=e},useTransition:function(){var e=hs(!1),t=e[0];return e=vh.bind(null,e[1]),Le().memoizedState=e,[t,e]},useMutableSource:function(){},useSyncExternalStore:function(e,t,n){var r=W,l=Le();if(L){if(n===void 0)throw Error(k(407));n=n()}else{if(n=t(),J===null)throw Error(k(349));(Vt&30)!==0||Uc(r,t,n)}l.memoizedState=n;var o={value:n,getSnapshot:t};return l.queue=o,vs(Kc.bind(null,r,o,e),[e]),r.flags|=2048,Pr(9,Qc.bind(null,r,o,n,t),void 0,null),n},useId:function(){var e=Le(),t=J.identifierPrefix;if(L){var n=Xe,r=Ye;n=(r&~(1<<32-Oe(r)-1)).toString(32)+n,t=":"+t+"R"+n,n=Cr++,0<n&&(t+="H"+n.toString(32)),t+=":"}else n=hh++,t=":"+t+"r"+n.toString(32)+":";return e.memoizedState=t},unstable_isNewReconciler:!1},kh={readContext:_e,useCallback:ed,useContext:_e,useEffect:$a,useImperativeHandle:jc,useInsertionEffect:Zc,useLayoutEffect:Jc,useMemo:td,useReducer:di,useRef:Gc,useState:function(){return di(_r)},useDebugValue:Wa,useDeferredValue:function(e){var t=Pe();return nd(t,X.memoizedState,e)},useTransition:function(){var e=di(_r)[0],t=Pe().memoizedState;return[e,t]},useMutableSource:Wc,useSyncExternalStore:Hc,useId:rd,unstable_isNewReconciler:!1},Sh={readContext:_e,useCallback:ed,useContext:_e,useEffect:$a,useImperativeHandle:jc,useInsertionEffect:Zc,useLayoutEffect:Jc,useMemo:td,useReducer:fi,useRef:Gc,useState:function(){return fi(_r)},useDebugValue:Wa,useDeferredValue:function(e){var t=Pe();return X===null?t.memoizedState=e:nd(t,X.memoizedState,e)},useTransition:function(){var e=fi(_r)[0],t=Pe().memoizedState;return[e,t]},useMutableSource:Wc,useSyncExternalStore:Hc,useId:rd,unstable_isNewReconciler:!1};xo={isMounted:function(e){return(e=e._reactInternals)?Ut(e)===e:!1},enqueueSetState:function(e,t,n){e=e._reactInternals;var r=ue(),l=gt(e),o=Ge(r,l);o.payload=t,n!==void 0&&n!==null&&(o.callback=n),t=ht(e,o,l),t!==null&&(Me(t,e,l,r),bl(t,e,l))},enqueueReplaceState:function(e,t,n){e=e._reactInternals;var r=ue(),l=gt(e),o=Ge(r,l);o.tag=1,o.payload=t,n!==void 0&&n!==null&&(o.callback=n),t=ht(e,o,l),t!==null&&(Me(t,e,l,r),bl(t,e,l))},enqueueForceUpdate:function(e,t){e=e._reactInternals;var n=ue(),r=gt(e),l=Ge(n,r);l.tag=2,t!==void 0&&t!==null&&(l.callback=t),t=ht(e,l,r),t!==null&&(Me(t,e,r,n),bl(t,e,r))}};xh=typeof WeakMap==="function"?WeakMap:Map;Nh=et.ReactCurrentOwner;ea={dehydrated:null,treeContext:null,retryLane:0};vd=function(e,t){for(var n=t.child;n!==null;){if(n.tag===5||n.tag===6)e.appendChild(n.stateNode);else if(n.tag!==4&&n.child!==null){n.child.return=n,n=n.child;continue}if(n===t)break;for(;n.sibling===null;){if(n.return===null||n.return===t)return;n=n.return}n.sibling.return=n.return,n=n.sibling}};na=function(){};gd=function(e,t,n,r){var l=e.memoizedProps;if(l!==r){e=t.stateNode,Ft(We.current);var o=null;switch(n){case"input":l=xi(e,l),r=xi(e,r),o=[];break;case"select":l=H({},l,{value:void 0}),r=H({},r,{value:void 0}),o=[];break;case"textarea":l=Ci(e,l),r=Ci(e,r),o=[];break;default:typeof l.onClick!=="function"&&typeof r.onClick==="function"&&(e.onclick=ql)}Pi(n,r);var i;n=null;for(d in l)if(!r.hasOwnProperty(d)&&l.hasOwnProperty(d)&&l[d]!=null)if(d==="style"){var a=l[d];for(i in a)a.hasOwnProperty(i)&&(n||(n={}),n[i]="")}else d!=="dangerouslySetInnerHTML"&&d!=="children"&&d!=="suppressContentEditableWarning"&&d!=="suppressHydrationWarning"&&d!=="autoFocus"&&(fr.hasOwnProperty(d)?o||(o=[]):(o=o||[]).push(d,null));for(d in r){var u=r[d];if(a=l!=null?l[d]:void 0,r.hasOwnProperty(d)&&u!==a&&(u!=null||a!=null))if(d==="style")if(a){for(i in a)!a.hasOwnProperty(i)||u&&u.hasOwnProperty(i)||(n||(n={}),n[i]="");for(i in u)u.hasOwnProperty(i)&&a[i]!==u[i]&&(n||(n={}),n[i]=u[i])}else n||(o||(o=[]),o.push(d,n)),n=u;else d==="dangerouslySetInnerHTML"?(u=u?u.__html:void 0,a=a?a.__html:void 0,u!=null&&a!==u&&(o=o||[]).push(d,u)):d==="children"?typeof u!=="string"&&typeof u!=="number"||(o=o||[]).push(d,""+u):d!=="suppressContentEditableWarning"&&d!=="suppressHydrationWarning"&&(fr.hasOwnProperty(d)?(u!=null&&d==="onScroll"&&b("scroll",e),o||a===u||(o=[])):(o=o||[]).push(d,u))}n&&(o=o||[]).push("style",n);var d=o;if(t.updateQueue=d)t.flags|=4}};yd=function(e,t,n,r){n!==r&&(t.flags|=4)};zh=typeof WeakSet==="function"?WeakSet:Set;Ah=Math.ceil,so=et.ReactCurrentDispatcher,Ua=et.ReactCurrentOwner,Ce=et.ReactCurrentBatchConfig,dn=xt(0);Id=function(e,t,n){if(e!==null)if(e.memoizedProps!==t.pendingProps||fe.current)de=!0;else{if((e.lanes&n)===0&&(t.flags&128)===0)return de=!1,Ch(e,t,n);de=(e.flags&131072)!==0?!0:!1}else de=!1,L&&(t.flags&1048576)!==0&&Mc(t,no,t.index);switch(t.lanes=0,t.tag){case 2:var r=t.type;Vl(e,t),e=t.pendingProps;var l=wn(t,oe.current);vn(t,n),l=La(null,t,r,e,l,n);var o=Va();return t.flags|=1,typeof l==="object"&&l!==null&&typeof l.render==="function"&&l.$$typeof===void 0?(t.tag=1,t.memoizedState=null,t.updateQueue=null,pe(r)?(o=!0,eo(t)):o=!1,t.memoizedState=l.state!==null&&l.state!==void 0?l.state:null,Ma(t),l.updater=xo,t.stateNode=l,l._reactInternals=t,Zi(t,r,e,n),t=ji(null,t,r,!0,o,n)):(t.tag=0,L&&o&&Pa(t),ae(null,t,l,n),t=t.child),t;case 16:r=t.elementType;e:{switch(Vl(e,t),e=t.pendingProps,l=r._init,r=l(r._payload),t.type=r,l=t.tag=Vh(r),e=Ie(r,e),l){case 0:t=qi(null,t,r,e,n);break e;case 1:t=Es(null,t,r,e,n);break e;case 11:t=xs(null,t,r,e,n);break e;case 14:t=Ns(null,t,r,Ie(r.type,e),n);break e}throw Error(k(306,r,""))}return t;case 0:return r=t.type,l=t.pendingProps,l=t.elementType===r?l:Ie(r,l),qi(e,t,r,l,n);case 1:return r=t.type,l=t.pendingProps,l=t.elementType===r?l:Ie(r,l),Es(e,t,r,l,n);case 3:e:{if(pd(t),e===null)throw Error(k(387));r=t.pendingProps,o=t.memoizedState,l=o.element,Vc(e,t),oo(t,r,null,n);var i=t.memoizedState;if(r=i.element,o.isDehydrated)if(o={element:r,isDehydrated:!1,cache:i.cache,pendingSuspenseBoundaries:i.pendingSuspenseBoundaries,transitions:i.transitions},t.updateQueue.baseState=o,t.memoizedState=o,t.flags&256){l=Nn(Error(k(423)),t),t=Cs(e,t,r,n,l);break e}else if(r!==l){l=Nn(Error(k(424)),t),t=Cs(e,t,r,n,l);break e}else for(ye=mt(t.stateNode.containerInfo.firstChild),we=t,L=!0,De=null,n=Bc(t,null,r,n),t.child=n;n;)n.flags=n.flags&-3|4096,n=n.sibling;else{if(kn(),r===l){t=je(e,t,n);break e}ae(e,t,r,n)}t=t.child}return t;case 5:return $c(t),e===null&&Yi(t),r=t.type,l=t.pendingProps,o=e!==null?e.memoizedProps:null,i=l.children,Wi(r,l)?i=null:o!==null&&Wi(r,o)&&(t.flags|=32),fd(e,t),ae(e,t,i,n),t.child;case 6:return e===null&&Yi(t),null;case 13:return md(e,t,n);case 4:return Fa(t,t.stateNode.containerInfo),r=t.pendingProps,e===null?t.child=Sn(t,null,r,n):ae(e,t,r,n),t.child;case 11:return r=t.type,l=t.pendingProps,l=t.elementType===r?l:Ie(r,l),xs(e,t,r,l,n);case 7:return ae(e,t,t.pendingProps,n),t.child;case 8:return ae(e,t,t.pendingProps.children,n),t.child;case 12:return ae(e,t,t.pendingProps.children,n),t.child;case 10:e:{if(r=t.type._context,l=t.pendingProps,o=t.memoizedProps,i=l.value,F(ro,r._currentValue),r._currentValue=i,o!==null)if(Fe(o.value,i)){if(o.children===l.children&&!fe.current){t=je(e,t,n);break e}}else for(o=t.child,o!==null&&(o.return=t);o!==null;){var a=o.dependencies;if(a!==null){i=o.child;for(var u=a.firstContext;u!==null;){if(u.context===r){if(o.tag===1){u=Ge(-1,n&-n),u.tag=2;var d=o.updateQueue;if(d!==null){d=d.shared;var h=d.pending;h===null?u.next=u:(u.next=h.next,h.next=u),d.pending=u}}o.lanes|=n,u=o.alternate,u!==null&&(u.lanes|=n),Xi(o.return,n,t),a.lanes|=n;break}u=u.next}}else if(o.tag===10)i=o.type===t.type?null:o.child;else if(o.tag===18){if(i=o.return,i===null)throw Error(k(341));i.lanes|=n,a=i.alternate,a!==null&&(a.lanes|=n),Xi(i,n,t),i=o.sibling}else i=o.child;if(i!==null)i.return=o;else for(i=o;i!==null;){if(i===t){i=null;break}if(o=i.sibling,o!==null){o.return=i.return,i=o;break}i=i.return}o=i}ae(e,t,l.children,n),t=t.child}return t;case 9:return l=t.type,r=t.pendingProps.children,vn(t,n),l=_e(l),r=r(l),t.flags|=1,ae(e,t,r,n),t.child;case 14:return r=t.type,l=Ie(r,t.pendingProps),l=Ie(r.type,l),Ns(e,t,r,l,n);case 15:return cd(e,t,t.type,t.pendingProps,n);case 17:return r=t.type,l=t.pendingProps,l=t.elementType===r?l:Ie(r,l),Vl(e,t),t.tag=1,pe(r)?(e=!0,eo(t)):e=!1,vn(t,n),ad(t,r,l),Zi(t,r,l,n),ji(null,t,r,!0,e,n);case 19:return hd(e,t,n);case 22:return dd(e,t,n)}throw Error(k(156,t.tag))};Md=typeof reportError==="function"?reportError:function(e){console.error(e)};Po.prototype.render=ja.prototype.render=function(e){var t=this._internalRoot;if(t===null)throw Error(k(409));_o(e,t,null,null)};Po.prototype.unmount=ja.prototype.unmount=function(){var e=this._internalRoot;if(e!==null){this._internalRoot=null;var t=e.containerInfo;Wt(function(){_o(null,e,null,null)}),t[Je]=null}};Po.prototype.unstable_scheduleHydration=function(e){if(e){var t=dc();e={blockedOn:null,target:e,priority:t};for(var n=0;n<at.length&&t!==0&&t<at[n].priority;n++);at.splice(n,0,e),n===0&&pc(e)}};sc=function(e){switch(e.tag){case 3:var t=e.stateNode;if(t.current.memoizedState.isDehydrated){var n=Jn(t.pendingLanes);n!==0&&(wa(t,n|1),me(t,K()),(O&6)===0&&(En=K()+500,Nt()))}break;case 13:Wt(function(){var r=qe(e,1);if(r!==null){var l=ue();Me(r,e,1,l)}}),qa(e,1)}};ka=function(e){if(e.tag===13){var t=qe(e,134217728);if(t!==null){var n=ue();Me(t,e,134217728,n)}qa(e,134217728)}};cc=function(e){if(e.tag===13){var t=gt(e),n=qe(e,t);if(n!==null){var r=ue();Me(n,e,t,r)}qa(e,t)}};dc=function(){return M};fc=function(e,t){var n=M;try{return M=e,t()}finally{M=n}};Ii=function(e,t,n){switch(t){case"input":if(Ni(e,n),t=n.name,n.type==="radio"&&t!=null){for(n=e;n.parentNode;)n=n.parentNode;n=n.querySelectorAll("input[name="+JSON.stringify(""+t)+'][type="radio"]');for(t=0;t<n.length;t++){var r=n[t];if(r!==e&&r.form===e.form){var l=wo(r);if(!l)throw Error(k(90));Hs(r),Ni(r,l)}}}break;case"textarea":Qs(e,n);break;case"select":t=n.value,t!=null&&fn(e,!!n.multiple,t,!1)}};qs=Ya;js=Wt;Qh={usingClientEntryPoint:!1,Events:[Ar,ln,wo,Zs,Js,Ya]},Xn={findFiberByHostInstance:Ot,bundleType:0,version:"18.3.1",rendererPackageName:"react-dom"},Kh={bundleType:Xn.bundleType,version:Xn.version,rendererPackageName:Xn.rendererPackageName,rendererConfig:Xn.rendererConfig,overrideHookState:null,overrideHookStateDeletePath:null,overrideHookStateRenamePath:null,overrideProps:null,overridePropsDeletePath:null,overridePropsRenamePath:null,setErrorHandler:null,setSuspenseHandler:null,scheduleUpdate:null,currentDispatcherRef:et.ReactCurrentDispatcher,findHostInstanceByFiber:function(e){return e=nc(e),e===null?null:e.stateNode},findFiberByHostInstance:Xn.findFiberByHostInstance||Hh,findHostInstancesForRefresh:null,scheduleRefresh:null,scheduleRoot:null,setRefreshHandler:null,getCurrentFiber:null,reconcilerVersion:"18.3.1-next-f1338f8080-20240426"};if(typeof __REACT_DEVTOOLS_GLOBAL_HOOK__<"u"){if(qt=__REACT_DEVTOOLS_GLOBAL_HOOK__,!qt.isDisabled&&qt.supportsFiber)try{ho=qt.inject(Kh),$e=qt}catch(e){}}Fd=Qh,Ud=Ya});var Zd=al((l0,Gd)=>{Yd();function Xd(){if(typeof __REACT_DEVTOOLS_GLOBAL_HOOK__>"u"||typeof __REACT_DEVTOOLS_GLOBAL_HOOK__.checkDCE!=="function")return;try{__REACT_DEVTOOLS_GLOBAL_HOOK__.checkDCE(Xd)}catch(e){console.error(e)}}Xd(),Gd.exports=tu});var Jd=al((Xh)=>{var Or=Ue(Zd(),1);Xh.createRoot=Or.createRoot,Xh.hydrateRoot=Or.hydrateRoot;var Yh});var sf=Ue(zt(),1),cf=Ue(Jd(),1);var D=Ue(zt(),1);var Ao=Ue(zt(),1);var qd=(e)=>e.replace(/([a-z0-9])([A-Z])/g,"$1-$2").toLowerCase(),Io=(...e)=>e.filter((t,n,r)=>{return Boolean(t)&&t.trim()!==""&&r.indexOf(t)===n}).join(" ").trim();var Mr=Ue(zt(),1);var jd={xmlns:"http://www.w3.org/2000/svg",width:24,height:24,viewBox:"0 0 24 24",fill:"none",stroke:"currentColor",strokeWidth:2,strokeLinecap:"round",strokeLinejoin:"round"};var ef=Mr.forwardRef(({color:e="currentColor",size:t=24,strokeWidth:n=2,absoluteStrokeWidth:r,className:l="",children:o,iconNode:i,...a},u)=>{return Mr.createElement("svg",{ref:u,...jd,width:t,height:t,stroke:e,strokeWidth:r?Number(n)*24/Number(t):n,className:Io("lucide",l),...a},[...i.map(([d,h])=>Mr.createElement(d,h)),...Array.isArray(o)?o:[o]])});var S=(e,t)=>{let n=Ao.forwardRef(({className:r,...l},o)=>Ao.createElement(ef,{ref:o,iconNode:t,className:Io(`lucide-${qd(e)}`,r),...l}));return n.displayName=`${e}`,n};var Fr=S("ArrowRight",[["path",{d:"M5 12h14",key:"1ays0h"}],["path",{d:"m12 5 7 7-7 7",key:"xquz4c"}]]);var Pn=S("Bot",[["path",{d:"M12 8V4H8",key:"hb8ula"}],["rect",{width:"16",height:"12",x:"4",y:"8",rx:"2",key:"enze0r"}],["path",{d:"M2 14h2",key:"vft8re"}],["path",{d:"M20 14h2",key:"4cs60a"}],["path",{d:"M15 13v2",key:"1xurst"}],["path",{d:"M9 13v2",key:"rq6x2g"}]]);var Rr=S("Brain",[["path",{d:"M12 5a3 3 0 1 0-5.997.125 4 4 0 0 0-2.526 5.77 4 4 0 0 0 .556 6.588A4 4 0 1 0 12 18Z",key:"l5xja"}],["path",{d:"M12 5a3 3 0 1 1 5.997.125 4 4 0 0 1 2.526 5.77 4 4 0 0 1-.556 6.588A4 4 0 1 1 12 18Z",key:"ep3f8r"}],["path",{d:"M15 13a4.5 4.5 0 0 1-3-4 4.5 4.5 0 0 1-3 4",key:"1p4c4q"}],["path",{d:"M17.599 6.5a3 3 0 0 0 .399-1.375",key:"tmeiqw"}],["path",{d:"M6.003 5.125A3 3 0 0 0 6.401 6.5",key:"105sqy"}],["path",{d:"M3.477 10.896a4 4 0 0 1 .585-.396",key:"ql3yin"}],["path",{d:"M19.938 10.5a4 4 0 0 1 .585.396",key:"1qfode"}],["path",{d:"M6 18a4 4 0 0 1-1.967-.516",key:"2e4loj"}],["path",{d:"M19.967 17.484A4 4 0 0 1 18 18",key:"159ez6"}]]);var tt=S("ChartColumn",[["path",{d:"M3 3v16a2 2 0 0 0 2 2h16",key:"c24i48"}],["path",{d:"M18 17V9",key:"2bz60n"}],["path",{d:"M13 17V5",key:"1frdt8"}],["path",{d:"M8 17v-3",key:"17ska0"}]]);var Et=S("ChevronDown",[["path",{d:"m6 9 6 6 6-6",key:"qrunsl"}]]);var Ct=S("CircleCheck",[["circle",{cx:"12",cy:"12",r:"10",key:"1mglay"}],["path",{d:"m9 12 2 2 4-4",key:"dzmm74"}]]);var br=S("Clock",[["circle",{cx:"12",cy:"12",r:"10",key:"1mglay"}],["polyline",{points:"12 6 12 12 16 14",key:"68esgv"}]]);var Br=S("Cloud",[["path",{d:"M17.5 19H9a7 7 0 1 1 6.71-9h1.79a4.5 4.5 0 1 1 0 9Z",key:"p7xjir"}]]);var Qt=S("Compass",[["path",{d:"m16.24 7.76-1.804 5.411a2 2 0 0 1-1.265 1.265L7.76 16.24l1.804-5.411a2 2 0 0 1 1.265-1.265z",key:"9ktpf1"}],["circle",{cx:"12",cy:"12",r:"10",key:"1mglay"}]]);var Lr=S("CreditCard",[["rect",{width:"20",height:"14",x:"2",y:"5",rx:"2",key:"ynyp8z"}],["line",{x1:"2",x2:"22",y1:"10",y2:"10",key:"1b3vmo"}]]);var Vr=S("Cuboid",[["path",{d:"m21.12 6.4-6.05-4.06a2 2 0 0 0-2.17-.05L2.95 8.41a2 2 0 0 0-.95 1.7v5.82a2 2 0 0 0 .88 1.66l6.05 4.07a2 2 0 0 0 2.17.05l9.95-6.12a2 2 0 0 0 .95-1.7V8.06a2 2 0 0 0-.88-1.66Z",key:"1u2ovd"}],["path",{d:"M10 22v-8L2.25 9.15",key:"11pn4q"}],["path",{d:"m10 14 11.77-6.87",key:"1kt1wh"}]]);var Kt=S("FolderGit2",[["path",{d:"M9 20H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h3.9a2 2 0 0 1 1.69.9l.81 1.2a2 2 0 0 0 1.67.9H20a2 2 0 0 1 2 2v5",key:"1w6njk"}],["circle",{cx:"13",cy:"12",r:"2",key:"1j92g6"}],["path",{d:"M18 19c-2.8 0-5-2.2-5-5v8",key:"pkpw2h"}],["circle",{cx:"20",cy:"19",r:"2",key:"1obnsp"}]]);var $r=S("Gem",[["path",{d:"M6 3h12l4 6-10 13L2 9Z",key:"1pcd5k"}],["path",{d:"M11 3 8 9l4 13 4-13-3-6",key:"1fcu3u"}],["path",{d:"M2 9h20",key:"16fsjt"}]]);var zn=S("Github",[["path",{d:"M15 22v-4a4.8 4.8 0 0 0-1-3.5c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4",key:"tonef"}],["path",{d:"M9 18c-4.51 2-5-2-7-2",key:"9comsn"}]]);var Tn=S("Globe",[["circle",{cx:"12",cy:"12",r:"10",key:"1mglay"}],["path",{d:"M12 2a14.5 14.5 0 0 0 0 20 14.5 14.5 0 0 0 0-20",key:"13o1zl"}],["path",{d:"M2 12h20",key:"9i4pu4"}]]);var Wr=S("HandHeart",[["path",{d:"M11 14h2a2 2 0 1 0 0-4h-3c-.6 0-1.1.2-1.4.6L3 16",key:"1ifwr1"}],["path",{d:"m7 20 1.6-1.4c.3-.4.8-.6 1.4-.6h4c1.1 0 2.1-.4 2.8-1.2l4.6-4.4a2 2 0 0 0-2.75-2.91l-4.2 3.9",key:"17abbs"}],["path",{d:"m2 15 6 6",key:"10dquu"}],["path",{d:"M19.5 8.5c.7-.7 1.5-1.6 1.5-2.7A2.73 2.73 0 0 0 16 4a2.78 2.78 0 0 0-5 1.8c0 1.2.8 2 1.5 2.8L16 12Z",key:"1h3036"}]]);var Hr=S("Heart",[["path",{d:"M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z",key:"c3ymky"}]]);var nt=S("House",[["path",{d:"M15 21v-8a1 1 0 0 0-1-1h-4a1 1 0 0 0-1 1v8",key:"5wwlr5"}],["path",{d:"M3 10a2 2 0 0 1 .709-1.528l7-5.999a2 2 0 0 1 2.582 0l7 5.999A2 2 0 0 1 21 10v9a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z",key:"1d0kgt"}]]);var Ur=S("Lightbulb",[["path",{d:"M15 14c.2-1 .7-1.7 1.5-2.5 1-.9 1.5-2.2 1.5-3.5A6 6 0 0 0 6 8c0 1 .2 2.2 1.5 3.5.7.7 1.3 1.5 1.5 2.5",key:"1gvzjb"}],["path",{d:"M9 18h6",key:"x1upvd"}],["path",{d:"M10 22h4",key:"ceow96"}]]);var In=S("Linkedin",[["path",{d:"M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z",key:"c2jq9f"}],["rect",{width:"4",height:"12",x:"2",y:"9",key:"mk3on5"}],["circle",{cx:"4",cy:"4",r:"2",key:"bt5ra8"}]]);var _t=S("Mail",[["rect",{width:"20",height:"16",x:"2",y:"4",rx:"2",key:"18n3k1"}],["path",{d:"m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7",key:"1ocrg3"}]]);var An=S("MapPin",[["path",{d:"M20 10c0 4.993-5.539 10.193-7.399 11.799a1 1 0 0 1-1.202 0C9.539 20.193 4 14.993 4 10a8 8 0 0 1 16 0",key:"1r0f0z"}],["circle",{cx:"12",cy:"10",r:"3",key:"ilqhr7"}]]);var Qr=S("Menu",[["line",{x1:"4",x2:"20",y1:"12",y2:"12",key:"1e0a9i"}],["line",{x1:"4",x2:"20",y1:"6",y2:"6",key:"1owob3"}],["line",{x1:"4",x2:"20",y1:"18",y2:"18",key:"yk5zj1"}]]);var Dn=S("MessageCircle",[["path",{d:"M7.9 20A9 9 0 1 0 4 16.1L2 22Z",key:"vv11sd"}]]);var Kr=S("Paintbrush",[["path",{d:"m14.622 17.897-10.68-2.913",key:"vj2p1u"}],["path",{d:"M18.376 2.622a1 1 0 1 1 3.002 3.002L17.36 9.643a.5.5 0 0 0 0 .707l.944.944a2.41 2.41 0 0 1 0 3.408l-.944.944a.5.5 0 0 1-.707 0L8.354 7.348a.5.5 0 0 1 0-.707l.944-.944a2.41 2.41 0 0 1 3.408 0l.944.944a.5.5 0 0 0 .707 0z",key:"18tc5c"}],["path",{d:"M9 8c-1.804 2.71-3.97 3.46-6.583 3.948a.507.507 0 0 0-.302.819l7.32 8.883a1 1 0 0 0 1.185.204C12.735 20.405 16 16.792 16 15",key:"ytzfxy"}]]);var Yr=S("Phone",[["path",{d:"M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z",key:"foiqr5"}]]);var Xr=S("Plug",[["path",{d:"M12 22v-5",key:"1ega77"}],["path",{d:"M9 8V2",key:"14iosj"}],["path",{d:"M15 8V2",key:"18g5xt"}],["path",{d:"M18 8v5a4 4 0 0 1-4 4h-4a4 4 0 0 1-4-4V8Z",key:"osxo6l"}]]);var Gr=S("Puzzle",[["path",{d:"M15.39 4.39a1 1 0 0 0 1.68-.474 2.5 2.5 0 1 1 3.014 3.015 1 1 0 0 0-.474 1.68l1.683 1.682a2.414 2.414 0 0 1 0 3.414L19.61 15.39a1 1 0 0 1-1.68-.474 2.5 2.5 0 1 0-3.014 3.015 1 1 0 0 1 .474 1.68l-1.683 1.682a2.414 2.414 0 0 1-3.414 0L8.61 19.61a1 1 0 0 0-1.68.474 2.5 2.5 0 1 1-3.014-3.015 1 1 0 0 0 .474-1.68l-1.683-1.682a2.414 2.414 0 0 1 0-3.414L4.39 8.61a1 1 0 0 1 1.68.474 2.5 2.5 0 1 0 3.014-3.015 1 1 0 0 1-.474-1.68l1.683-1.682a2.414 2.414 0 0 1 3.414 0z",key:"w46dr5"}]]);var Zr=S("Quote",[["path",{d:"M16 3a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2 1 1 0 0 1 1 1v1a2 2 0 0 1-2 2 1 1 0 0 0-1 1v2a1 1 0 0 0 1 1 6 6 0 0 0 6-6V5a2 2 0 0 0-2-2z",key:"rib7q0"}],["path",{d:"M5 3a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2 1 1 0 0 1 1 1v1a2 2 0 0 1-2 2 1 1 0 0 0-1 1v2a1 1 0 0 0 1 1 6 6 0 0 0 6-6V5a2 2 0 0 0-2-2z",key:"1ymkrd"}]]);var Jr=S("RefreshCw",[["path",{d:"M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8",key:"v9h5vc"}],["path",{d:"M21 3v5h-5",key:"1q7to0"}],["path",{d:"M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16",key:"3uifl3"}],["path",{d:"M8 16H3v5",key:"1cv678"}]]);var qr=S("Rocket",[["path",{d:"M4.5 16.5c-1.5 1.26-2 5-2 5s3.74-.5 5-2c.71-.84.7-2.13-.09-2.91a2.18 2.18 0 0 0-2.91-.09z",key:"m3kijz"}],["path",{d:"m12 15-3-3a22 22 0 0 1 2-3.95A12.88 12.88 0 0 1 22 2c0 2.72-.78 7.5-6 11a22.35 22.35 0 0 1-4 2z",key:"1fmvmk"}],["path",{d:"M9 12H4s.55-3.03 2-4c1.62-1.08 5 0 5 0",key:"1f8sc4"}],["path",{d:"M12 15v5s3.03-.55 4-2c1.08-1.62 0-5 0-5",key:"qeys4"}]]);var On=S("Search",[["circle",{cx:"11",cy:"11",r:"8",key:"4ej97u"}],["path",{d:"m21 21-4.3-4.3",key:"1qie3q"}]]);var jr=S("Send",[["path",{d:"M14.536 21.686a.5.5 0 0 0 .937-.024l6.5-19a.496.496 0 0 0-.635-.635l-19 6.5a.5.5 0 0 0-.024.937l7.93 3.18a2 2 0 0 1 1.112 1.11z",key:"1ffxy3"}],["path",{d:"m21.854 2.147-10.94 10.939",key:"12cjpa"}]]);var Yt=S("Settings",[["path",{d:"M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z",key:"1qme2f"}],["circle",{cx:"12",cy:"12",r:"3",key:"1v7zrd"}]]);var Xt=S("Shield",[["path",{d:"M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z",key:"oel41y"}]]);var el=S("ShoppingCart",[["circle",{cx:"8",cy:"21",r:"1",key:"jimo8o"}],["circle",{cx:"19",cy:"21",r:"1",key:"13723u"}],["path",{d:"M2.05 2.05h2l2.66 12.42a2 2 0 0 0 2 1.58h9.78a2 2 0 0 0 1.95-1.57l1.65-7.43H5.12",key:"9zh506"}]]);var tl=S("Star",[["path",{d:"M11.525 2.295a.53.53 0 0 1 .95 0l2.31 4.679a2.123 2.123 0 0 0 1.595 1.16l5.166.756a.53.53 0 0 1 .294.904l-3.736 3.638a2.123 2.123 0 0 0-.611 1.878l.882 5.14a.53.53 0 0 1-.771.56l-4.618-2.428a2.122 2.122 0 0 0-1.973 0L6.396 21.01a.53.53 0 0 1-.77-.56l.881-5.139a2.122 2.122 0 0 0-.611-1.879L2.16 9.795a.53.53 0 0 1 .294-.906l5.165-.755a2.122 2.122 0 0 0 1.597-1.16z",key:"r04s7s"}]]);var nl=S("Terminal",[["polyline",{points:"4 17 10 11 4 5",key:"akl6gq"}],["line",{x1:"12",x2:"20",y1:"19",y2:"19",key:"q2wloq"}]]);var Mn=S("Twitter",[["path",{d:"M22 4s-.7 2.1-2 3.4c1.6 10-9.4 17.3-18 11.6 2.2.1 4.4-.6 6-2C3 15.5.5 9.6 3 5c2.2 2.6 5.6 4.1 9 4-.9-4.2 4-6.6 7-3.8 1.1 0 3-1.2 3-1.2z",key:"pff0z6"}]]);var rl=S("X",[["path",{d:"M18 6 6 18",key:"1bl5f8"}],["path",{d:"m6 6 12 12",key:"d8bk6v"}]]);var Fn=S("Youtube",[["path",{d:"M2.5 17a24.12 24.12 0 0 1 0-10 2 2 0 0 1 1.4-1.4 49.56 49.56 0 0 1 16.2 0A2 2 0 0 1 21.5 7a24.12 24.12 0 0 1 0 10 2 2 0 0 1-1.4 1.4 49.55 49.55 0 0 1-16.2 0A2 2 0 0 1 2.5 17",key:"1q2vi4"}],["path",{d:"m10 15 5-3-5-3z",key:"1jp15x"}]]);var tf=Ue(zt(),1),Gh=Symbol.for("react.element"),Zh=Symbol.for("react.fragment"),Jh=Object.prototype.hasOwnProperty,qh=tf.__SECRET_INTERNALS_DO_NOT_USE_OR_YOU_WILL_BE_FIRED.ReactCurrentOwner,jh={key:!0,ref:!0,__self:!0,__source:!0};function nf(e,t,n){var r,l={},o=null,i=null;n!==void 0&&(o=""+n),t.key!==void 0&&(o=""+t.key),t.ref!==void 0&&(i=t.ref);for(r in t)Jh.call(t,r)&&!jh.hasOwnProperty(r)&&(l[r]=t[r]);if(e&&e.defaultProps)for(r in t=e.defaultProps,t)l[r]===void 0&&(l[r]=t[r]);return{$$typeof:Gh,type:e,key:o,ref:i,props:l,_owner:qh.current}}var Pt=Zh,c=nf,y=nf;async function nu(e,t){let n=await fetch("actions",{method:"POST",headers:{"content-type":"application/json"},body:JSON.stringify({action:e,args:t})}),r=await n.json().catch(()=>({}));if(!n.ok||r.error)throw Error(r.error||`Request failed (${n.status})`);return r.data}var e0={boxSizing:"border-box",paddingTop:"var(--safe-area-inset-top)",minHeight:"100vh",background:"var(--bg)",overflowX:"clip",position:"relative"},rf=[{icon:Tn,title:"\uD83C\uDF10 Full-Stack Web Development",desc:"End-to-end web solutions with modern frameworks and AI optimization"},{icon:Qr,title:"\uD83D\uDCF1 Mobile App Development",desc:"Native and cross-platform mobile apps with intelligent features"},{icon:Pn,title:"\uD83E\uDD16 AI Integration & Automation",desc:"Smart automation and AI integration to streamline your workflows"},{icon:Br,title:"☁️ Cloud Deployment & DevOps",desc:"Scalable cloud infrastructure with CI/CD and monitoring"},{icon:Xt,title:"\uD83D\uDD10 Cybersecurity & Website Protection",desc:"Enterprise-grade security, SSL, and threat protection"},{icon:el,title:"\uD83D\uDED2 E-commerce Solutions",desc:"Custom online stores with payment processing and inventory management"},{icon:Lr,title:"\uD83D\uDCB3 Payment Gateway Integration",desc:"Secure payment processing with multiple gateway support"},{icon:tt,title:"\uD83D\uDCCA Business Dashboards & Analytics",desc:"Real-time insights with AI-powered data visualization"},{icon:Xr,title:"\uD83D\uDD0C API Development & Integrations",desc:"Custom APIs and third-party service integrations"},{icon:Gr,title:"\uD83E\uDDE9 Custom Business Software",desc:"Tailored software solutions for unique business needs"},{icon:Kr,title:"\uD83C\uDFA8 UI/UX Design",desc:"User-centered design with AI-driven user experience optimization"},{icon:qr,title:"⚡ Website Optimization & SEO",desc:"Performance optimization and search engine visibility"},{icon:Jr,title:"\uD83D\uDD04 Website Maintenance & Support",desc:"Ongoing maintenance, updates, and technical support"},{icon:Vr,title:"\uD83D\uDCC8 SaaS Product Development",desc:"Build scalable SaaS products with AI-powered features"}],lf=[{icon:"\uD83C\uDFE0",title:"Smart Home Automation Hub",tags:["AI","IoT","Automation","Household"],desc:"An intelligent AI-powered platform that unifies smart home devices, learns user behavior patterns, and automatically optimizes energy consumption, lighting, and security across the entire household.",badge:"AI-Powered · 95% efficiency boost"},{icon:"\uD83D\uDD12",title:"AI-Powered Security System",tags:["AI","Computer Vision","Security","Household"],desc:"Advanced neural network-based surveillance system that detects anomalies, recognizes family members, and sends real-time alerts. Features facial recognition, motion prediction, and intelligent threat assessment.",badge:"99.7% accuracy · Real-time"},{icon:"\uD83D\uDD27",title:"Predictive Home Maintenance AI",tags:["Predictive AI","Automation","Household","IoT"],desc:"Smart predictive system that monitors home appliances and infrastructure, detects potential failures before they occur, and automatically schedules maintenance. Reduces repair costs by up to 70%.",badge:"Predictive · Cost-saving"},{icon:"⚡",title:"Smart Energy Management System",tags:["AI Optimization","Energy","Household","Sustainability"],desc:"AI-driven energy optimization platform that analyzes consumption patterns, integrates with renewable energy sources, and automatically adjusts usage to minimize costs and carbon footprint while maintaining comfort.",badge:"40% energy reduction · Sustainable"},{icon:"\uD83C\uDFE1",title:"AI-Powered Home Assistant",tags:["AI","Voice","Household","Automation"],desc:"A comprehensive voice-controlled home assistant that manages everything from climate control to grocery lists, using natural language processing and machine learning.",badge:"NLP · Voice-controlled"},{icon:"\uD83D\uDCA7",title:"Smart Irrigation System",tags:["AI","IoT","Sustainability","Household"],desc:"AI-driven irrigation system that analyzes soil moisture, weather forecasts, and plant types to optimize water usage, reducing water waste by up to 50% while maintaining healthy gardens.",badge:"50% water savings · Smart"},{icon:"\uD83C\uDF00",title:"AI Air Quality Monitor",tags:["AI","Health","Household","IoT"],desc:"Intelligent air quality monitoring system that detects pollutants, allergens, and CO2 levels, providing real-time recommendations for ventilation and air purification.",badge:"Health-focused · Real-time"},{icon:"\uD83C\uDF73",title:"Smart Kitchen Assistant",tags:["AI","Household","Automation","IoT"],desc:"AI-powered kitchen assistant that helps with meal planning, inventory management, and recipe suggestions based on dietary preferences and available ingredients.",badge:"Meal planning · Smart"}],of=[{icon:"\uD83D\uDCBB",cat:"Web Development",date:"Dec 15, 2026",title:"Building Scalable Web Apps with AI",desc:"Discover how AI-powered tools are revolutionizing the way we build scalable, high-performance web applications. From intelligent code generation to automated testing."},{icon:"\uD83E\uDD16",cat:"AI & Automation",date:"Dec 10, 2026",title:"The Future of AI in Web Development",desc:"Explore how artificial intelligence is reshaping the web development landscape. From automated design systems to intelligent code assistants and beyond."},{icon:"☁️",cat:"DevOps & Cloud",date:"Dec 5, 2026",title:"Cloud Deployment Strategies for 2026",desc:"Learn about the latest cloud deployment strategies, including serverless architectures, containerization, and AI-driven infrastructure management."},{icon:"\uD83D\uDEE1️",cat:"Cybersecurity",date:"Nov 28, 2026",title:"AI-Powered Cybersecurity Solutions",desc:"Discover how AI is transforming cybersecurity with intelligent threat detection, real-time monitoring, and automated response systems for modern web applications."},{icon:"\uD83D\uDDC4️",cat:"Data Science",date:"Nov 20, 2026",title:"AI-Powered Data Analytics",desc:"Learn how AI is transforming data analytics with predictive models, automated insights, and intelligent data visualization for better business decisions."},{icon:"\uD83D\uDCF1",cat:"Mobile Development",date:"Nov 15, 2026",title:"AI-Powered Mobile Apps",desc:"Discover how AI is enhancing mobile app experiences with intelligent features like personalization, voice recognition, and predictive analytics."},{icon:"\uD83D\uDD12",cat:"Security",date:"Nov 10, 2026",title:"AI-Driven Security Trends",desc:"Explore the latest trends in AI-driven security, including automated threat hunting, zero-trust architecture, and intelligent compliance monitoring."},{icon:"\uD83D\uDCC8",cat:"Business",date:"Nov 5, 2026",title:"AI ROI: Measuring Success",desc:"Learn how to measure the ROI of AI investments in your business, from operational efficiency gains to revenue growth and competitive advantage."}],af=[{name:"Sarah Mitchell",role:"CEO, Bloom & Co. Boutique",tag:"E-commerce Solution",text:"Working with VyBac Solution was an absolute game-changer for our business. They didn't just build us a website — they created a complete digital ecosystem that doubled our online sales in just three months. Their AI-powered analytics helped us understand our customers better than ever before. The team was professional, responsive, and truly understood our vision from day one."},{name:"James Peterson",role:"Founder, TechStart Inc.",tag:"AI Automation",text:"The AI integration and automation solutions provided by VyBac Solution transformed our entire workflow. What used to take our team 20 hours a week now runs automatically in the background. Their deep understanding of AI and machine learning is truly impressive. They didn't just deliver a product — they became a strategic partner in our growth journey. I can't recommend them enough."},{name:"Maria Rodriguez",role:"Director, GreenScape Landscaping",tag:"Web Development",text:"We were struggling to get our landscaping business online effectively until we found VyBac Solution. They built us a stunning website with integrated booking and payment systems that has completely transformed how we operate. Our bookings have increased by 150%, and we're now able to manage everything from a single dashboard. Their support team is always available and incredibly helpful."},{name:"David Chen",role:"CTO, CloudSync Solutions",tag:"Cloud & DevOps",text:"When we needed a robust cloud infrastructure and DevOps setup, VyBac Solution delivered beyond our expectations. Their expertise in cloud deployment, security, and scalability is world-class. They implemented a CI/CD pipeline that has reduced our deployment time by 80% and significantly improved our system reliability. Their team's technical knowledge and problem-solving abilities are outstanding."}],He=[{icon:Rr,title:"// AI · build your brand",body:y(Pt,{children:["Our ",c("mark",{children:"AI-powered engine"})," crafts ",c("mark",{children:"full, professional websites"})," for businesses — from restaurants to boutiques. No fluff, just intelligent code and design that converts."]}),price:"$200 flat",perks:["AI-optimized responsive design","Smart domain + hosting setup","Intelligent contact forms & booking"],tag:"AI limited to first 3 clients",detail:"Launch in 48 hours · 100+ businesses served"},{icon:tl,title:"// AI · review exchange",body:y(Pt,{children:["In return for our ",c("mark",{children:"AI-crafted $200 website"}),", we ask for an ",c("mark",{children:"honest review"})," about your experience. Your feedback helps our AI learn and refine our craft."]}),price:null,perks:["AI-assisted review generation","We share your business with our AI network","Build a long-term AI-powered relationship"],tag:"AI · win-win partnership",detail:"200+ verified reviews · 4.9/5 average rating"},{icon:Tn,title:"// AI · get featured",body:y(Pt,{children:["Every business we build for gets the ",c("mark",{children:"opportunity to be featured"})," on our ",c("mark",{children:"AI-powered VyBac Solution showcase"})," page. Thousands of potential customers will see your site through our intelligent recommendation engine."]}),price:null,perks:["AI-optimized portfolio placement","Smart social media shoutout",'Badge: "AI VyBac Solution Certified"'],tag:"AI boost your visibility",detail:"10K+ monthly visitors · Featured businesses see 3x growth"},{icon:Pn,title:"// AI · smart automation",body:y(Pt,{children:["Our ",c("mark",{children:"intelligent automation"})," goes beyond websites. We build ",c("mark",{children:"AI-powered tools"})," that handle your customer inquiries, bookings, and follow-ups automatically — saving you hours every week."]}),price:null,perks:["AI chatbot for 24/7 customer support","Smart booking & scheduling system","Automated email follow-ups & marketing"],tag:"Save 20+ hours weekly",detail:"85% faster response times · 3x ROI increase"},{icon:Xt,title:"// AI · security & reliability",body:y(Pt,{children:["Your business deserves ",c("mark",{children:"enterprise-grade security"})," and ",c("mark",{children:"99.9% uptime"}),". Our AI monitors your site 24/7, detects threats in real-time, and ensures your customers always have a seamless experience."]}),price:null,perks:["AI-powered threat detection","Automated backups & recovery","Global CDN & load balancing"],tag:"99.9% uptime guaranteed",detail:"24/7 AI monitoring · 50ms average response time"}];function uf(){return y(Pt,{children:[y("span",{className:"px-6 text-[0.85rem] text-[#b1bac4]",children:["\uD83C\uDF7D️ full restaurant site — ",c("b",{className:"rounded-full bg-[rgba(88,166,255,.06)] px-3 py-0.5 font-semibold text-[#58a6ff]",children:"$200"})," ",c("b",{className:"rounded-full bg-[rgba(240,136,62,.08)] px-3 py-0.5 text-[0.6rem] text-[#f0883e]",children:"AI·optimized"})," ⭐ portfolio + review"]}),y("span",{className:"px-6 text-[0.85rem] text-[#b1bac4]",children:["\uD83D\uDD52 ",c("strong",{children:"first 3"})," restaurants only ",c("b",{className:"rounded-full bg-[rgba(240,136,62,.08)] px-3 py-0.5 text-[0.6rem] text-[#f0883e]",children:"2 left"})]}),c("span",{className:"px-6 text-[0.85rem] text-[#b1bac4]",children:"✅ 100% satisfaction · AI-powered"}),c("span",{className:"px-6 text-[0.85rem] text-[#b1bac4]",children:"\uD83D\uDC8E VyBac Solution AI: $200 + review exchange"})]})}function ru(){let[e,t]=D.useState(!1),[n,r]=D.useState(0),[l,o]=D.useState(!1),[i,a]=D.useState(""),[u,d]=D.useState(typeof window<"u"?window.innerWidth:1200),[h,w]=D.useState(!1),[v,x]=D.useState(!1),[N,_]=D.useState(!1),[R,f]=D.useState(!1),[s,p]=D.useState(null),[g,E]=D.useState({name:"",email:"",subject:"",message:""}),[P,z]=D.useState(!1),[T,Q]=D.useState(null),[A,he]=D.useState(null),[Rn,lu]=D.useState(""),[ou,iu]=D.useState(!1),[au,uu]=D.useState(null),[su,Do]=D.useState(null),[cu,df]=D.useState(null),[du,ff]=D.useState(null),[pf,mf]=D.useState([]);D.useEffect(()=>{let m=()=>{if(d(window.innerWidth),window.innerWidth>850)t(!1)};return window.addEventListener("resize",m),()=>window.removeEventListener("resize",m)},[]),D.useEffect(()=>{if(!e)return;let m=(I)=>{if(I.key==="Escape")t(!1)};return window.addEventListener("keydown",m),()=>window.removeEventListener("keydown",m)},[e]),D.useEffect(()=>{let m=Array.from({length:30},(I,ve)=>({id:ve,left:Math.random()*100,delay:Math.random()*12,duration:8+Math.random()*14,size:10+Math.random()*10,text:Math.random()>0.5?"01":"10"}));mf(m)},[]);let fu=async()=>{let I=(await nu("records.list",{collection:"contact_messages"}))?.records||[];df(I.length)};D.useEffect(()=>{fu().catch(()=>ff("Saved messages are unavailable in this preview."))},[]),D.useEffect(()=>{if(l)return;let m=setInterval(()=>r((I)=>(I+1)%He.length),5000);return()=>clearInterval(m)},[l]);let Re=i.trim().toLowerCase(),ll=D.useMemo(()=>Re?rf.filter((m)=>(m.title+m.desc).toLowerCase().includes(Re)):rf,[Re]),ol=D.useMemo(()=>Re?lf.filter((m)=>(m.title+m.desc+m.tags.join(" ")).toLowerCase().includes(Re)):lf,[Re]),il=D.useMemo(()=>Re?of.filter((m)=>(m.title+m.desc+m.cat).toLowerCase().includes(Re)):of,[Re]),Oo=u<=580?2:6,pu=u<=580?2:u<=1024?4:6,mu=u<=580?2:u<=1024?4:6,hf=u<=580?1:3,vf=h?ll:ll.slice(0,Oo),gf=v?ol:ol.slice(0,pu),yf=N?il:il.slice(0,mu),wf=R?af:af.slice(0,hf),bn=(m)=>{t(!1),document.getElementById(m)?.scrollIntoView({behavior:"smooth"})},kf=(m)=>{let I=m.currentTarget;I.style.backgroundImage=`radial-gradient(circle at ${m.clientX}px ${m.clientY}px, rgba(88,166,255,.08) 0%, transparent 32%), radial-gradient(ellipse at 90% 80%, rgba(63,185,80,.05) 0%, transparent 50%)`};async function Sf(m){if(m.preventDefault(),he(null),Q(null),!g.name.trim()||!g.email.trim()||!g.message.trim()){he("Add your name, email, and message.");return}if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(g.email)){he("Enter a valid email address.");return}z(!0);let I=`contact-${Date.now()}-${Math.random().toString(36).slice(2,8)}`;try{await nu("records.create",{collection:"contact_messages",value:{...g,createdAt:new Date().toISOString()},idempotency_key:I}),await fu(),Q("Thank you for your message! We’ll get back to you soon."),E({name:"",email:"",subject:"",message:""})}catch(ve){he(ve?.message||"Could not save your message. Try again.")}z(!1)}async function xf(m){if(m.preventDefault(),Do(null),uu(null),!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(Rn)){Do("Enter a valid email address.");return}iu(!0);let I=`newsletter-${Date.now()}-${Math.random().toString(36).slice(2,8)}`;try{await nu("records.create",{collection:"newsletter_subscriptions",value:{email:Rn,createdAt:new Date().toISOString()},idempotency_key:I}),uu("Subscribed. Your email is saved."),lu("")}catch(ve){Do(ve?.message||"Could not save your subscription.")}iu(!1)}return y("div",{"data-safe-area-inset-root":!0,style:e0,onMouseMove:kf,children:[c("div",{className:"data-stream","aria-hidden":"true",children:pf.map((m)=>c("span",{style:{left:`${m.left}%`,animationDelay:`${m.delay}s`,animationDuration:`${m.duration}s`,fontSize:`${m.size}px`},children:m.text},m.id))}),c("header",{"data-safe-area-sticky-top":!0,className:"sticky z-[1000] border-b border-[var(--line)] bg-[rgba(10,14,20,.85)] backdrop-blur-xl",style:{top:"var(--safe-area-inset-top)"},children:y("div",{className:"mx-auto flex max-w-[1280px] flex-wrap items-center justify-between gap-3 px-4 py-2 sm:px-6",children:[y("a",{href:"#top",className:"flex shrink-0 items-center gap-2","aria-label":"VyBac Solution home",children:[c("span",{className:"flex h-[42px] w-[42px] items-center justify-center rounded-[10px] bg-gradient-to-br from-[#58a6ff] to-[#3fb950] text-2xl font-bold text-[#0a0e14] shadow-lg",children:"V"}),y("span",{className:"hidden items-center gap-2 text-[1.4rem] font-bold tracking-tight min-[851px]:flex",children:[c("span",{className:"gradient-text",children:"vybacsolution"}),c("span",{className:"rounded-full border border-[rgba(88,166,255,.2)] bg-[rgba(88,166,255,.15)] px-2 py-0.5 text-[0.5rem] font-semibold tracking-widest text-[#58a6ff]",children:"AI"})]}),c("span",{className:"min-[851px]:hidden text-[1.1rem] font-bold",children:c("span",{className:"gradient-text",children:"vybacsolution"})})]}),y("label",{className:"relative min-w-[140px] flex-1 sm:max-w-[400px]",children:[c(On,{className:"absolute left-4 top-1/2 h-4 w-4 -translate-y-1/2 text-[#8b949e]"}),c("input",{value:i,onChange:(m)=>a(m.target.value),placeholder:"Ask AI anything...",className:"w-full rounded-[10px] border border-[var(--line)] bg-[rgba(10,14,20,.8)] py-2.5 pl-11 pr-3 text-sm text-white outline-none placeholder:text-[#6e7681] focus:border-[#58a6ff]"})]}),c("nav",{className:"hidden items-center gap-1 rounded-[10px] border border-[rgba(88,166,255,.08)] bg-[rgba(10,14,20,.6)] p-1 min-[851px]:flex","aria-label":"Main",children:[["Home","top",nt],["Services","services",Yt],["Projects","projects",Kt],["Explore","explore",Qt],["Contact","contact",_t]].map(([m,I,ve])=>y("button",{onClick:()=>bn(I),className:"flex items-center gap-1.5 whitespace-nowrap rounded-md px-3 py-1.5 text-[0.82rem] font-medium text-[#c9d1d9] hover:bg-[rgba(88,166,255,.05)] hover:text-white",children:[c(ve,{className:"h-3.5 w-3.5 text-[#58a6ff]"}),m]},I))}),y("button",{onClick:()=>t(!0),"aria-label":"Open navigation",className:"flex flex-col gap-[5px] rounded-[10px] border border-[rgba(88,166,255,.1)] bg-[rgba(10,14,20,.6)] px-3 py-2.5 min-[851px]:hidden",children:[c("span",{className:"block h-[2.5px] w-6 rounded bg-[#c9d1d9]"}),c("span",{className:"block h-[2.5px] w-6 rounded bg-[#c9d1d9]"}),c("span",{className:"block h-[2.5px] w-6 rounded bg-[#c9d1d9]"})]})]})}),c("div",{"data-safe-area-sticky-top":!0,className:"ticker-bar sticky z-[900] border-b border-[rgba(88,166,255,.06)] bg-[rgba(10,14,20,.85)] backdrop-blur-xl",children:y("div",{className:"mx-auto flex max-w-[1280px] items-center gap-3 px-4 py-1.5 sm:px-6",children:[y("span",{className:"flex shrink-0 items-center gap-1.5 whitespace-nowrap rounded-full border border-[rgba(88,166,255,.08)] bg-[rgba(88,166,255,.06)] px-3 py-1 text-[0.65rem] font-semibold uppercase tracking-wider text-[#58a6ff]",children:[c(nl,{className:"h-3.5 w-3.5"})," ",c("span",{className:"ticker-label-text",children:"AI · offer"})]}),c("div",{className:"ticker-track flex-1 overflow-hidden",children:y("div",{className:"ticker-slide",children:[c("span",{className:"flex shrink-0 items-center",children:c(uf,{})}),c("span",{className:"flex shrink-0 items-center",children:c(uf,{})})]})})]})}),y("main",{id:"top",className:"relative z-[1] mx-auto w-full max-w-[1200px] flex-1 px-4 py-8 sm:px-6 sm:py-11",children:[y("section",{className:"flex flex-col gap-6 min-[821px]:flex-row min-[821px]:items-stretch","aria-label":"Featured offer",children:[y("div",{className:"panel hero-image relative flex min-h-[220px] flex-1 items-end overflow-hidden min-[821px]:max-w-[30%] min-[821px]:min-h-[380px] max-[820px]:max-h-[320px]",children:[c("div",{className:"absolute inset-0 bg-[radial-gradient(circle_at_20%_20%,rgba(88,166,255,.35),transparent_55%),radial-gradient(circle_at_80%_80%,rgba(63,185,80,.28),transparent_50%),linear-gradient(150deg,#101b2e,#0a0e14)]"}),c("div",{className:"absolute left-5 top-5 h-12 w-12 rounded-full bg-[rgba(88,166,255,.18)] blur-md"}),y("div",{className:"relative p-6",children:[y("p",{className:"text-2xl font-bold leading-tight",children:["VyBac Solution",c("br",{}),c("span",{className:"gradient-text",children:"AI showcase"})]}),c("p",{className:"mt-2 text-sm text-[#b1bac4]",children:"A software development company building intelligent web solutions, built to convert."}),c("span",{className:"mt-4 inline-block rounded-full border border-white/10 bg-[rgba(10,14,20,.3)] px-3 py-1 text-[0.65rem] tracking-wider text-white/60",children:"● AI · neural engine v2.4"})]})]}),y("div",{className:"panel relative flex-1 overflow-hidden p-5 pb-14 sm:p-9 sm:pb-14",onMouseEnter:()=>o(!0),onMouseLeave:()=>o(!1),onTouchStart:()=>o(!0),onTouchEnd:()=>o(!1),children:[y("div",{className:"slide-active",children:[y("h1",{className:"flex flex-wrap items-center gap-3 text-[clamp(1.25rem,4vw,1.5rem)] font-bold text-[#f0f6fc]",children:[D.default.createElement(He[n].icon,{className:"h-6 w-6 text-[#58a6ff]"})," ",He[n].title]}),c("p",{className:"mt-3 max-w-[720px] leading-[1.8] text-[#b1bac4] [&_mark]:rounded [&_mark]:bg-[rgba(88,166,255,.12)] [&_mark]:px-1.5 [&_mark]:font-semibold [&_mark]:text-[#58a6ff]",children:He[n].body}),He[n].price&&y("div",{className:"mt-3 inline-block rounded-full border border-[rgba(88,166,255,.15)] bg-[rgba(88,166,255,.1)] px-5 py-1.5 text-lg font-bold text-[#58a6ff]",children:[He[n].price," ⚡"]}),c("ul",{className:"mt-4 flex flex-wrap gap-x-6 gap-y-2",children:He[n].perks.map((m)=>y("li",{className:"flex items-center gap-2 text-[0.85rem] text-[#c9d1d9]",children:[c(Ct,{className:"h-4 w-4 shrink-0 text-[#3fb950]"}),m]},m))}),y("div",{className:"mt-3 inline-block rounded-full border border-[rgba(240,136,62,.1)] bg-[rgba(240,136,62,.08)] px-4 py-1 text-[0.65rem] font-semibold text-[#f0883e]",children:["⭐ ",He[n].tag]}),c("p",{className:"mt-2 text-[0.85rem] text-[#8b949e]",children:He[n].detail})]},n),c("div",{className:"absolute bottom-4 left-1/2 flex -translate-x-1/2 gap-2",children:He.map((m,I)=>c("button",{"aria-label":`Go to slide ${I+1}`,onClick:()=>r(I),className:`h-2 w-2 rounded-full border transition ${I===n?"scale-[1.4] bg-[#58a6ff] shadow-[0_0_18px_rgba(88,166,255,.4)]":"bg-[#30363d] hover:bg-[rgba(88,166,255,.35)]"}`},I))})]})]}),Re&&y("p",{className:"mt-6 rounded-xl border border-[var(--line)] bg-[rgba(88,166,255,.05)] px-4 py-3 text-sm text-[#c9d1d9]",children:["Showing matches for “",c("strong",{className:"[overflow-wrap:anywhere]",children:i}),"”. ",c("button",{className:"ml-2 font-semibold text-[#58a6ff] underline",onClick:()=>a(""),children:"Clear search"})]}),y("section",{id:"services",className:"mt-16 scroll-mt-28",children:[y("h2",{className:"flex items-center gap-3 text-[1.8rem] font-bold",children:[c(Yt,{className:"h-7 w-7 text-[#58a6ff]"})," our services"]}),c("p",{className:"mb-8 mt-1 text-[#8b949e]",children:"AI-powered solutions for every business need — from a software development company, not an AI product."}),c("div",{className:"grid gap-5 sm:grid-cols-2 lg:grid-cols-3",style:{gridTemplateColumns:"repeat(auto-fill,minmax(280px,1fr))"},children:vf.map((m,I)=>y("article",{className:`card flex items-start gap-4 p-6 ${I>=Oo?"show-service":""}`,children:[c("span",{className:"flex h-11 w-11 shrink-0 items-center justify-center rounded-[10px] bg-[rgba(88,166,255,.06)] text-[#58a6ff]",children:c(m.icon,{className:"h-5 w-5"})}),y("div",{children:[c("h3",{className:"text-[0.95rem] font-semibold text-[#f0f6fc] [overflow-wrap:anywhere]",children:m.title}),c("p",{className:"mt-1 text-[0.8rem] leading-relaxed text-[#8b949e]",children:m.desc})]})]},m.title))}),ll.length===0&&c("p",{className:"rounded-xl border border-[var(--line)] p-5 text-sm text-[#8b949e]",children:"No services match your search."}),ll.length>Oo&&c("div",{className:"mt-6 flex justify-center",children:y("button",{onClick:()=>w((m)=>!m),className:"flex items-center gap-2 rounded-full border border-[rgba(88,166,255,.1)] bg-[rgba(88,166,255,.06)] px-8 py-2.5 text-sm font-semibold text-[#58a6ff] hover:bg-[rgba(88,166,255,.12)]",children:[h?"Show Less Services":"Show More Services"," ",c(Et,{className:`h-4 w-4 transition ${h?"rotate-180":""}`})]})})]}),y("section",{id:"projects",className:"mt-16 scroll-mt-28",children:[y("h2",{className:"flex items-center gap-3 text-[1.8rem] font-bold",children:[c(Kt,{className:"h-7 w-7 text-[#58a6ff]"})," featured projects"]}),c("p",{className:"mb-8 mt-1 text-[#8b949e]",children:"Showcasing our deep expertise in household AI, automation, and intelligent systems"}),c("div",{className:"grid gap-6 sm:grid-cols-2 lg:grid-cols-3",children:gf.map((m)=>y("article",{className:"card p-7",children:[c("div",{className:"mb-4 inline-block rounded-xl bg-[rgba(88,166,255,.06)] px-3 py-2 text-3xl",children:m.icon}),c("h3",{className:"text-lg font-bold text-[#f0f6fc] [overflow-wrap:anywhere]",children:m.title}),c("div",{className:"my-3 flex flex-wrap gap-1.5",children:m.tags.map((I)=>c("span",{className:"rounded-full border border-[rgba(88,166,255,.06)] bg-[rgba(88,166,255,.06)] px-2.5 py-0.5 text-[0.6rem] font-medium text-[#58a6ff]",children:I},I))}),c("p",{className:"text-[0.9rem] leading-[1.7] text-[#b1bac4]",children:m.desc}),y("span",{className:"mt-3 inline-block rounded-full border border-[rgba(63,185,80,.08)] bg-[rgba(63,185,80,.08)] px-3 py-1 text-[0.6rem] font-semibold text-[#3fb950]",children:["\uD83E\uDDE0 ",m.badge]})]},m.title))}),ol.length===0&&c("p",{className:"rounded-xl border border-[var(--line)] p-5 text-sm text-[#8b949e]",children:"No projects match your search."}),ol.length>pu&&c("div",{className:"mt-8 flex justify-center",children:y("button",{onClick:()=>x((m)=>!m),className:"flex items-center gap-2 rounded-full border border-[rgba(88,166,255,.1)] bg-[rgba(88,166,255,.06)] px-8 py-2.5 text-sm font-semibold text-[#58a6ff] hover:bg-[rgba(88,166,255,.12)]",children:[v?"Show Less Projects":"Show More Projects"," ",c(Et,{className:`h-4 w-4 transition ${v?"rotate-180":""}`})]})})]}),y("section",{id:"explore",className:"mt-16 scroll-mt-28",children:[y("h2",{className:"flex items-center gap-3 text-[1.8rem] font-bold",children:[c(Qt,{className:"h-7 w-7 text-[#58a6ff]"})," explore"]}),c("p",{className:"mb-8 mt-1 text-[#8b949e]",children:"Insights, tutorials, and thoughts on web development, AI, and digital innovation"}),c("div",{className:"grid gap-6 sm:grid-cols-2 lg:grid-cols-3",children:yf.map((m,I)=>y("article",{className:"card flex flex-col p-7",children:[c("span",{className:"mb-3 text-3xl",children:m.icon}),y("div",{className:"mb-2 flex items-center gap-2 text-[0.7rem] text-[#8b949e]",children:[c("span",{className:"rounded-full bg-[rgba(88,166,255,.06)] px-2.5 py-0.5 font-medium text-[#58a6ff]",children:m.cat}),c("span",{children:m.date})]}),c("h3",{className:"text-lg font-bold leading-snug text-[#f0f6fc] [overflow-wrap:anywhere]",children:m.title}),c("p",{className:"mt-2 flex-1 text-[0.9rem] leading-[1.7] text-[#b1bac4]",children:s===I?m.desc+" Read the full story in a future update — this preview keeps the original summary.":m.desc}),y("button",{onClick:()=>p(s===I?null:I),className:"mt-4 inline-flex w-fit items-center gap-2 text-[0.85rem] font-semibold text-[#58a6ff]",children:[s===I?"Show less":"Read More"," ",c(Fr,{className:"h-4 w-4"})]})]},m.title))}),il.length===0&&c("p",{className:"rounded-xl border border-[var(--line)] p-5 text-sm text-[#8b949e]",children:"No posts match your search."}),il.length>mu&&c("div",{className:"mt-8 flex justify-center",children:y("button",{onClick:()=>_((m)=>!m),className:"flex items-center gap-2 rounded-full border border-[rgba(88,166,255,.1)] bg-[rgba(88,166,255,.06)] px-8 py-2.5 text-sm font-semibold text-[#58a6ff] hover:bg-[rgba(88,166,255,.12)]",children:[N?"Show Less Posts":"Show More Posts"," ",c(Et,{className:`h-4 w-4 transition ${N?"rotate-180":""}`})]})})]}),y("section",{className:"mt-16",children:[y("h2",{className:"flex items-center gap-3 text-[1.8rem] font-bold",children:[c(Zr,{className:"h-7 w-7 text-[#58a6ff]"})," client testimonials"]}),c("p",{className:"mb-8 mt-1 text-[#8b949e]",children:"Real feedback from real clients who trusted us with their digital transformation"}),c("div",{className:"grid gap-6 md:grid-cols-2 lg:grid-cols-3",children:wf.map((m)=>y("article",{className:"card flex flex-col p-7",children:[y("div",{className:"mb-4 flex items-center gap-3",children:[c("span",{className:"flex h-14 w-14 shrink-0 items-center justify-center rounded-full border-2 border-[rgba(88,166,255,.1)] bg-gradient-to-br from-[rgba(88,166,255,.2)] to-[rgba(63,185,80,.1)] text-xl text-[#58a6ff]",children:m.name[0]}),y("div",{children:[c("h3",{className:"font-semibold text-[#f0f6fc]",children:m.name}),c("p",{className:"text-[0.8rem] text-[#8b949e]",children:m.role})]})]}),c("div",{className:"mb-2 tracking-[2px] text-[#f0883e]",children:"★★★★★"}),y("p",{className:"flex-1 text-[0.95rem] italic leading-[1.8] text-[#b1bac4]",children:["“",m.text,"”"]}),y("div",{className:"mt-4 flex items-center gap-2 border-t border-[rgba(88,166,255,.04)] pt-3",children:[c("span",{className:"rounded-full bg-[rgba(88,166,255,.06)] px-2.5 py-0.5 text-[0.6rem] font-medium text-[#58a6ff]",children:m.tag}),c("span",{className:"ml-auto text-[0.7rem] text-[#3fb950]",children:"✓ Verified Client"})]})]},m.name))}),y("div",{className:"mt-6 flex flex-wrap justify-center gap-3",children:[y("button",{onClick:()=>f((m)=>!m),className:"flex items-center gap-2 rounded-full border border-[rgba(88,166,255,.1)] bg-[rgba(88,166,255,.06)] px-8 py-2.5 text-sm font-semibold text-[#58a6ff] hover:bg-[rgba(88,166,255,.12)]",children:[R?"Show Less Testimonials":"Show More Testimonials"," ",c(Et,{className:`h-4 w-4 transition ${R?"rotate-180":""}`})]}),c("button",{onClick:()=>f(!0),className:"rounded-full px-4 py-2.5 text-sm font-semibold text-[#58a6ff] underline",children:"View All"})]})]}),y("section",{className:"mt-16 grid gap-8 lg:grid-cols-2",children:[y("div",{className:"card p-8",children:[y("h3",{className:"flex items-center gap-2 text-[1.3rem] font-bold",children:[c(tt,{className:"h-6 w-6 text-[#58a6ff]"})," our impact"]}),y("p",{className:"mt-3 leading-[1.9] text-[#b1bac4]",children:["Since our founding, our ",c("strong",{children:"AI algorithms"})," have helped ",c("strong",{children:"hundreds of businesses"})," establish a powerful online presence. Our intelligent systems analyze user behavior, optimize performance, and deliver ",c("mark",{className:"rounded bg-[rgba(88,166,255,.12)] px-1 font-semibold text-[#58a6ff]",children:"data-driven results"}),"."]}),c("div",{className:"mt-6 grid grid-cols-3 gap-3",children:[["200+","AI websites built"],["98%","client satisfaction"],["4.9★","average rating"]].map(([m,I])=>y("div",{className:"rounded-[10px] border border-[rgba(88,166,255,.04)] bg-black/20 p-3 text-center",children:[c("span",{className:"block font-mono text-[1.5rem] font-bold text-[#58a6ff] sm:text-[1.8rem]",children:m}),c("span",{className:"text-[0.65rem] uppercase tracking-wider text-[#8b949e]",children:I})]},I))}),c("div",{className:"mt-4 flex flex-wrap gap-2",children:["\uD83C\uDFC6 AI Innovation Award 2026","\uD83E\uDD47 Best AI Web Design 2026","\uD83C\uDFC5 Top AI Development Agency"].map((m)=>c("span",{className:"rounded-full border border-[rgba(88,166,255,.06)] bg-[rgba(10,14,20,.6)] px-4 py-1.5 text-[0.7rem] text-[#b1bac4]",children:m},m))})]}),y("div",{className:"card p-8",children:[y("h3",{className:"flex items-center gap-2 text-[1.3rem] font-bold",children:[c(Hr,{className:"h-6 w-6 text-[#58a6ff]"})," core values"]}),c("div",{className:"mt-3 grid gap-4 sm:grid-cols-2",children:[[Ur,"Innovation","We push boundaries with cutting-edge AI technologies to deliver intelligent, adaptive solutions."],[Wr,"Empathy","Our AI understands human needs, creating experiences that truly connect and resonate."],[$r,"Quality","Every pixel, every line of AI-generated code — crafted with meticulous attention to detail."],[Xt,"Integrity","Trust is our foundation. We're transparent about our AI, honest, and always deliver."]].map(([m,I,ve])=>y("div",{className:"rounded-[10px] border border-[rgba(88,166,255,.04)] bg-black/20 p-4",children:[y("h4",{className:"flex items-center gap-2 font-semibold text-[#58a6ff]",children:[c(m,{className:"h-4 w-4"}),I]}),c("p",{className:"mt-1 text-[0.8rem] leading-relaxed text-[#8b949e]",children:ve})]},I))})]})]}),y("section",{id:"contact",className:"panel mt-16 scroll-mt-28 p-5 sm:p-12",children:[y("h2",{className:"flex items-center gap-3 text-[1.8rem] font-bold",children:[c(_t,{className:"h-7 w-7 text-[#58a6ff]"})," get in touch"]}),c("p",{className:"mb-8 mt-1 text-[#8b949e]",children:"Have a project in mind? Let's build something amazing together."}),y("div",{className:"grid gap-8 lg:grid-cols-2",children:[y("div",{className:"flex flex-col gap-6",children:[c("div",{className:"flex flex-col gap-3",children:[[An,"Location","San Francisco, CA"],[_t,"Email","vybacsolution@gmail.com"],[Yr,"Phone","+1 (555) 123-4567"],[br,"Working Hours","Mon - Fri: 9:00 AM - 6:00 PM PST"]].map(([m,I,ve])=>y("div",{className:"flex items-center gap-4 rounded-xl border border-[rgba(88,166,255,.04)] bg-black/20 p-3",children:[c("span",{className:"flex h-10 w-10 shrink-0 items-center justify-center rounded-[10px] bg-[rgba(88,166,255,.06)] text-[#58a6ff]",children:c(m,{className:"h-4 w-4"})}),y("div",{className:"min-w-0",children:[c("h4",{className:"text-[0.8rem] font-medium text-[#8b949e]",children:I}),I==="Email"?c("a",{href:"mailto:vybacsolution@gmail.com",className:"font-medium text-[#f0f6fc] hover:text-[#58a6ff] [overflow-wrap:anywhere]",children:"vybacsolution@gmail.com"}):I==="Phone"?c("a",{href:"tel:+15551234567",className:"font-medium text-[#f0f6fc] hover:text-[#58a6ff]",children:"+1 (555) 123-4567"}):c("p",{className:"font-medium text-[#f0f6fc] [overflow-wrap:anywhere]",children:ve})]})]},I))}),y("div",{children:[c("h4",{className:"mb-3 text-[0.85rem] font-medium text-[#8b949e]",children:"Connect with us"}),c("div",{className:"flex gap-2",children:[zn,Mn,In,Fn,Dn].map((m,I)=>c("a",{href:"#contact","aria-label":"Social link",className:"flex h-10 w-10 items-center justify-center rounded-[10px] border border-[rgba(88,166,255,.04)] bg-black/20 text-[#8b949e] hover:text-[#58a6ff]",children:c(m,{className:"h-4 w-4"})},I))})]}),y("form",{onSubmit:Sf,className:"flex flex-col gap-4",noValidate:!0,children:[y("div",{children:[c("label",{htmlFor:"name",className:"mb-1 block text-[0.85rem] font-medium text-[#b1bac4]",children:"Your Name"}),c("input",{id:"name",value:g.name,onChange:(m)=>E({...g,name:m.target.value}),placeholder:"John Doe",className:"w-full rounded-[10px] border border-[rgba(88,166,255,.06)] bg-black/20 px-4 py-2.5 text-white outline-none focus:border-[rgba(88,166,255,.2)]"})]}),y("div",{children:[c("label",{htmlFor:"email",className:"mb-1 block text-[0.85rem] font-medium text-[#b1bac4]",children:"Email Address"}),c("input",{id:"email",type:"email",value:g.email,onChange:(m)=>E({...g,email:m.target.value}),placeholder:"john@example.com",className:"w-full rounded-[10px] border border-[rgba(88,166,255,.06)] bg-black/20 px-4 py-2.5 text-white outline-none focus:border-[rgba(88,166,255,.2)]"})]}),y("div",{children:[c("label",{htmlFor:"subject",className:"mb-1 block text-[0.85rem] font-medium text-[#b1bac4]",children:"Subject"}),c("input",{id:"subject",value:g.subject,onChange:(m)=>E({...g,subject:m.target.value}),placeholder:"Project Inquiry",className:"w-full rounded-[10px] border border-[rgba(88,166,255,.06)] bg-black/20 px-4 py-2.5 text-white outline-none focus:border-[rgba(88,166,255,.2)]"})]}),y("div",{children:[c("label",{htmlFor:"message",className:"mb-1 block text-[0.85rem] font-medium text-[#b1bac4]",children:"Message"}),c("textarea",{id:"message",value:g.message,onChange:(m)=>E({...g,message:m.target.value}),placeholder:"Tell us about your project...",className:"min-h-[100px] w-full resize-y rounded-[10px] border border-[rgba(88,166,255,.06)] bg-black/20 px-4 py-2.5 text-white outline-none focus:border-[rgba(88,166,255,.2)]"})]}),A&&c("p",{role:"alert",className:"rounded-lg border border-red-500/20 bg-red-500/10 px-3 py-2 text-sm text-red-300",children:A}),T&&c("p",{role:"status",className:"rounded-lg border border-emerald-500/20 bg-emerald-500/10 px-3 py-2 text-sm text-emerald-300",children:T}),du&&c("p",{className:"text-xs text-[#8b949e]",children:du}),y("button",{disabled:P,className:"inline-flex w-fit items-center justify-center gap-2 rounded-[10px] border border-[rgba(88,166,255,.15)] bg-[rgba(88,166,255,.08)] px-8 py-2.5 font-semibold text-[#58a6ff] hover:bg-[rgba(88,166,255,.15)] disabled:opacity-60",children:[P?"Saving…":"Send Message"," ",c(jr,{className:"h-4 w-4"})]}),cu!==null&&y("p",{className:"text-xs text-[#8b949e]",children:["Saved messages on record: ",cu]})]})]}),y("div",{className:"flex flex-col gap-4",children:[c("div",{className:"flex min-h-[280px] flex-1 items-center justify-center rounded-[14px] border border-[rgba(88,166,255,.06)] bg-[linear-gradient(150deg,#132036,#0a0e14)] p-6 text-center",children:y("div",{children:[c(An,{className:"mx-auto mb-3 h-8 w-8 text-[#58a6ff]"}),c("p",{className:"font-semibold text-[#f0f6fc]",children:"San Francisco, CA"}),c("p",{className:"mt-1 text-sm text-[#8b949e]",children:"A map is not available."})]})}),c("div",{className:"rounded-[10px] border border-[rgba(88,166,255,.04)] bg-black/20 px-5 py-3 text-center text-[0.9rem] text-[#b1bac4]",children:"\uD83D\uDCCD San Francisco, CA — We're here!"})]})]})]})]}),y("footer",{className:"relative z-[1] mt-16 border-t border-[rgba(88,166,255,.06)] bg-[rgba(10,14,20,.9)] px-4 pb-8 pt-16 backdrop-blur-xl sm:px-6",children:[y("div",{className:"mx-auto grid max-w-[1200px] gap-8 md:grid-cols-2 lg:grid-cols-[2fr_1fr_1fr_1fr_1fr]",children:[y("div",{children:[y("div",{className:"flex items-center gap-2 text-[1.3rem] font-bold",children:[c("span",{className:"gradient-text",children:"vybacsolution"}),c("span",{className:"rounded-full border border-[rgba(88,166,255,.2)] bg-[rgba(88,166,255,.15)] px-2 py-0.5 text-[0.5rem] font-semibold tracking-widest text-[#58a6ff]",children:"AI"})]}),c("p",{className:"mt-2 max-w-[320px] leading-[1.8] text-[0.9rem] text-[#8b949e]",children:"VyBac Solution is a software development company. Intelligent web solutions powered by artificial intelligence. Building the future, one line of code at a time."}),c("div",{className:"mt-5 flex gap-2",children:[zn,Mn,In,Fn,Dn].map((m,I)=>c("a",{href:"#top","aria-label":"Social link",className:"flex h-10 w-10 items-center justify-center rounded-[10px] border border-[rgba(88,166,255,.04)] bg-black/30 text-[#8b949e] hover:text-[#58a6ff]",children:c(m,{className:"h-4 w-4"})},I))}),y("form",{onSubmit:xf,className:"mt-5",noValidate:!0,children:[c("h4",{className:"mb-2 text-[0.85rem] font-semibold text-[#f0f6fc]",children:"Subscribe to our newsletter"}),y("div",{className:"flex flex-wrap gap-2",children:[c("input",{type:"email",value:Rn,onChange:(m)=>lu(m.target.value),placeholder:"Enter your email","aria-label":"Email for newsletter",className:"min-w-[200px] flex-1 rounded-lg border border-[rgba(88,166,255,.06)] bg-black/30 px-3 py-2 text-sm text-white outline-none focus:border-[rgba(88,166,255,.15)]"}),c("button",{disabled:ou,className:"rounded-lg border border-[rgba(88,166,255,.1)] bg-[rgba(88,166,255,.08)] px-4 py-2 text-sm font-semibold text-[#58a6ff] hover:bg-[rgba(88,166,255,.15)] disabled:opacity-60",children:ou?"Saving…":"Subscribe"})]}),su&&c("p",{role:"alert",className:"mt-2 text-sm text-red-300",children:su}),au&&c("p",{role:"status",className:"mt-2 text-sm text-emerald-300",children:au})]})]}),y("nav",{"aria-label":"Footer services",children:[c("h4",{className:"mb-4 font-semibold text-[#f0f6fc]",children:"Services"}),c("ul",{className:"space-y-2.5 text-[0.85rem] text-[#8b949e]",children:["Web Development","AI Integration","Cloud Solutions","UI/UX Design","E-commerce","Cybersecurity"].map((m)=>c("li",{children:c("button",{onClick:()=>bn("services"),className:"hover:text-[#58a6ff]",children:m})},m))})]}),y("nav",{"aria-label":"Footer company",children:[c("h4",{className:"mb-4 font-semibold text-[#f0f6fc]",children:"Company"}),c("ul",{className:"space-y-2.5 text-[0.85rem] text-[#8b949e]",children:["About Us","Our Work","Careers","Blog"].map((m)=>c("li",{children:c("button",{onClick:()=>bn(m==="Our Work"?"projects":m==="Blog"?"explore":"top"),className:"hover:text-[#58a6ff]",children:m})},m))})]}),y("nav",{"aria-label":"Footer resources",children:[c("h4",{className:"mb-4 font-semibold text-[#f0f6fc]",children:"Resources"}),c("ul",{className:"space-y-2.5 text-[0.85rem] text-[#8b949e]",children:["Documentation","Tutorials","Case Studies","Support"].map((m)=>c("li",{children:c("button",{onClick:()=>bn("explore"),className:"hover:text-[#58a6ff]",children:m})},m))})]}),y("div",{children:[c("h4",{className:"mb-4 font-semibold text-[#f0f6fc]",children:"Contact Info"}),y("ul",{className:"space-y-2.5 text-[0.85rem] text-[#8b949e]",children:[c("li",{children:"\uD83D\uDCCD San Francisco, CA"}),c("li",{children:c("a",{href:"mailto:vybacsolution@gmail.com",className:"hover:text-[#58a6ff] [overflow-wrap:anywhere]",children:"✉️ vybacsolution@gmail.com"})}),c("li",{children:c("a",{href:"tel:+15551234567",className:"hover:text-[#58a6ff]",children:"\uD83D\uDCDE +1 (555) 123-4567"})}),c("li",{children:"\uD83D\uDD52 Mon-Fri 9AM-6PM PST"})]})]})]}),y("div",{className:"mx-auto mt-8 flex max-w-[1200px] flex-wrap items-center justify-between gap-3 border-t border-[rgba(88,166,255,.06)] pt-6 text-[0.8rem] text-[#6e7681]",children:[c("p",{children:"© 2026 VyBac Solution. All rights reserved."}),y("div",{className:"flex gap-4 text-[0.75rem]",children:[c("span",{children:"Privacy Policy"}),c("span",{children:"Terms of Service"}),c("span",{children:"Cookie Policy"})]}),y("span",{className:"flex items-center gap-2",children:[c("span",{className:"pulse h-1.5 w-1.5 rounded-full bg-[#3fb950]"})," AI neural engine · v2.4 · active"]})]})]}),y("div",{className:"ai-status pointer-events-none fixed bottom-5 right-5 z-[999] flex items-center gap-2 rounded-full border border-[rgba(88,166,255,.08)] bg-[rgba(10,14,20,.8)] px-4 py-2 text-[0.65rem] font-mono text-white/30 backdrop-blur",children:[c("span",{className:"pulse h-1.5 w-1.5 rounded-full bg-[#3fb950]"})," AI · neural engine active"]}),e&&c("div",{className:"fixed inset-0 z-[10000] overflow-y-auto bg-black/80 pt-[max(1rem,var(--safe-area-inset-top))] backdrop-blur-xl",onClick:()=>t(!1),children:c("div",{className:"min-h-full flex items-start justify-end p-2",children:y("div",{className:"flex min-h-[560px] w-[300px] max-w-[85vw] flex-col gap-6 rounded-2xl border-l border-[rgba(88,166,255,.1)] bg-[rgba(10,14,20,.97)] p-6",onClick:(m)=>m.stopPropagation(),children:[y("div",{className:"flex items-center gap-2",children:[y("label",{className:"relative flex-1",children:[c(On,{className:"absolute left-2.5 top-1/2 h-4 w-4 -translate-y-1/2 text-[#8b949e]"}),c("input",{value:i,onChange:(m)=>a(m.target.value),placeholder:"Ask AI...",className:"w-full rounded-lg border border-[rgba(88,166,255,.08)] bg-black/30 py-2 pl-8 pr-2 text-sm text-white outline-none"})]}),c("button",{onClick:()=>t(!1),"aria-label":"Close menu",className:"flex h-10 w-10 shrink-0 items-center justify-center rounded-[10px] border border-[rgba(88,166,255,.08)] text-[#c9d1d9]",children:c(rl,{})})]}),c("nav",{className:"flex flex-col gap-3","aria-label":"Mobile",children:[["Home","top",nt],["Services","services",Yt],["Projects","projects",Kt],["Explore","explore",Qt],["Contact","contact",_t]].map(([m,I,ve])=>y("button",{onClick:()=>bn(I),className:"flex items-center gap-3 rounded-[10px] border border-[rgba(88,166,255,.04)] bg-[rgba(10,14,20,.4)] px-3 py-3 text-left font-medium text-[#c9d1d9] hover:text-white",children:[c(ve,{className:"h-5 w-5 text-[#58a6ff]"}),m]},I))}),c("p",{className:"mt-auto rounded-full border-t border-[rgba(88,166,255,.06)] bg-[rgba(10,14,20,.3)] p-3 text-center text-[0.7rem] text-[#6e7681]",children:"● VyBac Solution AI · v2.4 · neural"})]})})})]})}cf.createRoot(document.getElementById("root")).render(c(sf.default.StrictMode,{children:c(ru,{})}));
</script>
  <script data-metaai-external-links="1">(function(){function m(a){var h=a.getAttribute("href");if(!h)return;try{var u=new URL(h,document.baseURI);if(((u.protocol==="http:"||u.protocol==="https:")&&u.host!==location.host)||u.protocol==="mailto:"||u.protocol==="tel:"||u.protocol==="sms:"){a.target="_blank";a.rel="noopener noreferrer";}}catch(e){}}function s(){document.querySelectorAll("a[href]").forEach(m);}if(document.readyState!=="loading"){s();}else{document.addEventListener("DOMContentLoaded",s);}document.addEventListener("click",function(e){var a=e.target&&e.target.closest&&e.target.closest("a[href]");if(a){m(a);}},true);})();</script>
  <script type="application/json" data-clippy-inline-media-manifest="1">{"version":1,"slots":[]}</script>
</body>
</html>
