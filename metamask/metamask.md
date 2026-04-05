MetaMask enforces a 250 MB size limit on Snap NPM tarballs, but the check measures the compressed size on the wire, not the decompressed content.  

    Before downloading, npm.ts reads the HTTP Content-Length header and rejects anything over 250 MB.
    However, the actual decompressed content is never measured until after concat() has already buffered the entire entry in memory.
    Because gzip can compress repeated bytes at ratios up to 1000:1, an attacker can craft a tarball that is 2 MB on the wire but 2 GB in memory.

The result:  

    The pre-check approves the small compressed size (e.g., 2 MB).
    concat() allocates memory for the full decompressed content (e.g., 2 GB).
    Node.js hits the V8 heap limit, causing MetaMask to crash before the post-check can throw a controlled error.

Impact: Any Snap author with a free NPM account can trigger this for every MetaMask user who clicks Install. No special permissions or suspicious Snap requests are required — the Snap passes all review checks.
Steps To Reproduce

    Create a malicious Node.js package:
        Single file dist/bundle.js with 2 GB of null bytes:
        Code
        •39 Bytes
        Buffer.alloc(2 * 1024 * 1024 * 1024, 0)
        Compress with gzip level 9 → .tgz ~2 MB.
    Publish to NPM and create a valid snap.manifest.json pointing to this package.  
        The manifest passes review because it requests zero initialPermissions.
    Install the Snap in MetaMask:  
        Share the install URL or list in a directory.
        When the user clicks Install Snap, MetaMask fetches the tarball.
    Observe the behavior:
        Pre-check in npm.ts:242 reads Content-Length → ~2 MB. Assertion tarballSize <= 262_144_000 passes.
        MetaMask decompresses the stream and calls concat(). Memory grows to ~2 GB.
        Before the post-check at line 476 can run, Node.js hits the V8 heap limit:
        Code
        •81 Bytes
        FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory
    Local reproduction without publishing:  
        node pocs/snp003/poc.js → builds a real .tgz with ~967:1 compression ratio and confirms the pre-check passes while concat() allocates the full buffer.
        node pocs/snp003/check.js → verifies the order of pre-check (line 242), concat() (line 471), and post-check (line 476) in the source.

Supporting Material / References

    PoC scripts:  
        poc.js → real gzip bomb (~0.31 MB compressed → 300 MB decompressed), shows pre-check passes, memory allocation, and post-check ordering.
        check.js → prints pre-check, concat, and post-check execution order from source.
    Vulnerable file:  
    Size limit: TARBALL_SIZE_SAFETY_LIMIT = 262_144_000 (250 MB), applied in the wrong place.  
    References:  
    CWE-400: Uncontrolled Resource Consumption  
    Zip bomb compression research  
    concat-stream behavior – buffers entire input before callback

Impact
Impact
An attacker with a free NPM account can publish a malicious Snap package that crashes MetaMask for every user who installs it.  
Effects:

    Hard crash: MetaMask does not show an error; it simply disappears.
        Browser extension: All open tabs lose MetaMask connection.
        Mobile app: App force-closes.
    Lost operations: Any transaction or approval in progress (swaps, bridges, NFT mints, etc.) is lost.
    Repeatable crashes: Because the crash occurs during installation, any retry triggers the crash again. MetaMask remains unusable until the Snap is removed from the installation queue — a catch-22 for non-technical users.

Scale and persistence:

    Passive propagation: The attacker only needs to publish the Snap once. Every future install triggers the crash.
    Amplified impact: If listed in MetaMask's Snap directory, shared in DeFi communities, or promoted socially, every user who clicks Install during this window is affected.
    No special permissions required: The Snap requests zero initialPermissions, so it passes review. The malicious payload resides in the tarball structure, not in the Snap’s declared capabilities. The package appears benign until extraction.

Targeted attacks:  

    A determined attacker could exploit timing, e.g., during a major token launch or airdrop, to maximize the number of affected users and potentially lock them out when financial stakes are highest.

1 attachment

    F5611759: poc.zip

Bot:
 posted a comment. 
21 hours ago
Thank you for your report, and happy new year! As the MetaMask team returns from the holidays, we are working through a large backlog of reports that we've received. As a result, you may experience a longer than usual wait time before your report is triaged. Rest assured we look forward to reviewing your report as soon as we can. 
h1_analyst_akaay
 posted a comment. 
20 hours ago
Hello @nxprince,
Thank you for your submission!
Your report has passed the preliminary analyst review. Please note that this does not confirm validation — the status may change after further review.
Next in workflow is for our team to validate and reproduce the issue, evaluating its accuracy and security impact. You will be notified when the team has reviewed and made an assessment on your report.
We’ll keep you updated as the process moves forward. Have a great day!
Thanks,
@h1_analyst_akaay
