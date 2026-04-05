The REGEX comparator in the @vercel/flags-core SDK evaluates user-supplied input against dynamically constructed regular expressions without validating the safety of the regex pattern. Certain patterns, such as ^(a+)+$, can trigger catastrophic backtracking, which causes the Node.js event loop to block for several seconds, preventing the server from processing other requests.  
Because Node.js is single-threaded, this results in a Denial of Service (DoS) condition. Any deployment using the REGEX comparator with a vulnerable pattern is affected. No authentication or special privileges are required — the attacker simply provides crafted input via normal request fields (e.g., user.email or user.id).  
Steps To Reproduce

    Configure a flag rule using the REGEX comparator with a vulnerable pattern, for example:
    Send a request where the evaluated field contains crafted input such as:
    Observe that:

    Regex evaluation takes significantly longer than normal execution
    The Node.js event loop is blocked during this time
    Concurrent requests are delayed or queued

    (Optional verification) Schedule a setImmediate() callback before evaluation and confirm it does not execute until after the regex completes, indicating the event loop is blocked.

Supporting Material / References

    Proof-of-concept script: poc.js demonstrating:  
    Execution time increase from milliseconds to seconds  
    Event loop blocking behavior  
    Impact on concurrent request handling  
    Relevant source code:  
    packages/vercel-flags-core/src/evaluate.ts (REGEX comparator implementation)

Attachment/reference: Include a zip file with the proof-of-concept code (poc.zip).
Impact
Summary
The @vercel/flags-core REGEX comparator is vulnerable to a Regular Expression Denial of Service (ReDoS). An attacker can send crafted input that triggers catastrophic backtracking during regex evaluation, which blocks the Node.js event loop.
While the event loop is blocked, the server cannot process other incoming requests, resulting in a full Denial of Service (DoS).
Exploitation can lead to:

    Legitimate requests timing out or being delayed
    Queued requests causing significant latency
    Sustained service unavailability with low request rates
    Potential exhaustion of server resources due to accumulated connections

No authentication or special privileges are required. Any endpoint using a regex-based flag rule is exposed. In Node.js environments, this can completely disrupt service since the single-threaded event loop cannot handle concurrent requests while blocked.

