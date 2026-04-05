# Hackrush CTF Writeup

## 1. Bait-and-switch-easy (CRC32 Collision)

**The Challenge:**
We were given a netcat command (nc 4.188.84.14 8888) and a PDF file with a CRC32 integrity check. The goal was to forge a second, totally valid PDF that maintained the exact same CRC32 hash as the original (04FEA22E), but had a completely different MD5 hash.

**The Lightbulb Moment:**
At first glance, this smelled like a classic hash collision nightmare. However, the challenge dropped a massive hint: CRC32 is not a cryptographic hash. That changed the game entirely. Because CRC32 is linear, we didn't need to waste time brute-forcing anything. We could just mathematically reverse or adjust the bytes at the end of the file to force the hash we wanted.

**The Exploit Steps:**

* **Breaking the MD5:** First, I made a copy of the original PDF and just appended a small, harmless comment right after the %%EOF marker. As expected, this completely scrambled the MD5, but it also ruined the CRC32.
* **Fixing the CRC32:** To get the CRC32 back to 04FEA22E, I fired up a Python script (python_crc32_forcer.py). I fed it the modified PDF and the target hash, and it calculated a neat little 4-byte patch (9718DC22).
* **Putting it Together:** I appended that patch to the file. The result? A perfectly valid PDF that opened without errors, had a brand new MD5 hash, but perfectly spoofed the original CRC32.

**The Hustle:**
The actual exploitation was smooth, but the tooling fought me a bit. I didn't have crc32 native in PowerShell, so I had to lean on 7-Zip to check my work. I was also missing nc, so I threw together a quick Python socket client to talk to the server and submit my base64-encoded PDFs. I hit a brief snag with UTF-16 encoding messing up my script, but swapping to UTF-8 cleared it right up.

**The Flag:** h@CkRuSH2O26{crc32_1s_n0t_coll1s10n_r3s1st4nt}

---

## 2. bait-and-switch-hard (MD5 Collision)

**The Setup:**
Round two with PDFs, but this time the difficulty spiked. We were given a PDF protected by an MD5 hash, and the objective was to craft a new, working PDF that had the exact same MD5, but a totally different SHA256 hash.

**The Realization:**
Unlike CRC32, you can't just mathematically brute-force or reverse MD5 by appending a few bytes. But there was a hint about looking at the "full binary structure." That’s when it clicked: I didn't need to generate a new collision from scratch. The PDF was already rigged! It was using a known technique (like a UniColl attack) where two distinct blocks of binary data are pre-calculated to yield the exact same MD5 hash, and both were embedded right there in the file.

**Digging into the Hex:**
I threw the PDF into a hex viewer and went hunting. Sure enough, there were two key payload regions: the primary block that the PDF was actively using, and an alternate "evil" block secretly tucked away after the EOF marker.

**The Struggle:**
I initially thought I could just lazily copy-paste 128 bytes from the hidden block over the active one. Nope. That completely broke the MD5. It turns out that MD5 processes data in strict 64-byte chunks, so block alignment and null-byte padding are absolutely critical. Doing this manually in a hex editor was a recipe for disaster and endless typos.

**The Fix:**
I ditched the manual edits and wrote a Python script to handle the surgery. I found the exact offset where the actual payload started (skipping the padding), measured its length, and extracted the exact corresponding chunk from the hidden block. The script cleanly swapped them out. The result? The MD5 stayed perfectly intact, the SHA256 flipped, and the PDF still opened without a hitch.

**Cashing In:**
Just like the first challenge, I used my Python socket script to connect to port 9999, fired over the base64 encodings of the original and the mutated PDF, and the server coughed up the flag.

**The Flag:** h@CkRuSH2O26{md5_c0ll1s10n_1s_d3c4d3s_0ld}

---

## 3. OTP chapter 3

**The Setup:**
This one started off with a local screenshot and a couple of web endpoints for a verification system (process.php and check.php).

**The Exploit:**
The core of the challenge came down to parameter tampering. There was a specific variable being passed around called the "goodness" value. To bypass the verification phase, all I had to do was intercept the request and manipulate that value.

**The Snag:**
It sounds simple, but my browser's developer tools were fighting me. Every time I tried to edit the request in the browser, it threw an error and refused to work.

**The Pivot:**
Instead of wrestling with the browser UI, I ditched it and moved to the terminal. I used Copilot right from the command line to help format and fire off the modified request. Sending it directly via the CLI bypassed whatever front-end friction the browser was causing, and the server accepted the spoofed "goodness" value.

**The Flag:** HRCTF{SM4LL_M1ST4K3_B1G_PR0BL3M}

---

## 4. The Admins & Archives (SQLi & WAF Bypass)

**The Recon:**
We were given an IP and told to "Talk to the admin." Poking around the basic endpoints (/admin, /search), the server headers quickly gave away that it was running Flask (Werkzeug).

**The Roadblock (The WAF):**
There was an OWASP hint pointing toward SQL Injection and WAF (Web Application Firewall) bypass, which meant standard payloads weren't going to cut it. I quickly noticed the WAF was incredibly aggressive—it wasn't just blocking the SQL OR keyword, it was doing strict substring matching and blocking the letters or entirely. Even harmless words like "world" were getting nuked. It also blocked standard -- SQL comments.

**The Exploit:**
Since classic OR 1=1 injections were dead on arrival, I pivoted to a UNION SELECT approach and swapped out the blocked -- comments for /* */.

* **Breaking In:** A payload like ' UNION SELECT 1,2,3 /* successfully bypassed the filter. By tweaking the numbers, I mapped out the column counts for the different queries (3 for login, 5 for search, 4 for the admin query).
* **Extracting Data:** With UNION working, I dumped employee info from the search page. I found out "Manish from Management" had a passcode. The WAF was still being a nuisance—any extracted data that contained the letters "or" was filtered out of the output, leaving some fields blank—but it was enough to proceed.

**Scoring the Flags:**

* **Flag 1 (The Admins):** Once I leveraged the injection to bypass the login and hit the /admin panel, the first flag was just sitting there right in the HTML source code.
* **Flag 2 (Archives):** I noticed the admin report form (a POST request) was also injectable. I used another UNION SELECT to explore the database schema and stumbled across a hidden table named IITGN_ARCHIVE_2008. A quick SELECT * from that table handed over the second flag.

**The Flags:** * HRCTF{7RUSH_1N_7H3_D474}
* HRCTF{4DM1N_M1GHT_N0T_N0T1C3}

---

## 5. watch_me (Video Streaming & Manifests)

**The Setup:**
We were given a link to watch a "cool video" ([http://4.188.84.14:7777](http://4.188.84.14:7777)). There was also a cheeky hint warning about a "visual dilemma" and reminding us to double-check if a character was a capital 'O' or a zero '0'.

**The Hunt:**
Just playing the video normally, the first piece of the puzzle was right there in plain sight: the text hls_ flashed on the screen. But to get the rest, I had to look behind the scenes. I popped open the browser's developer console, tracked the network requests, and forced a download of the video stream.

**Digging into the Playlists:**
This led me to an .m3u8 manifest file. If you know how HLS (HTTP Live Streaming) works, you know these files act like a playlist. Inspecting it revealed that the server wasn't just hosting one video—it was serving three different quality levels. I downloaded all three specific quality streams, converted them to MP4s, and watched each one carefully. Sure enough, each quality tier had its own hidden clue.

**The Final Piece:**
With three clues in hand, I took a closer look at the hex code of the files. The hex data dropped a massive hint about DASH (Dynamic Adaptive Streaming over HTTP), another video streaming protocol. Using that "dash code," I was able to locate and generate a 4th, hidden video. That final video gave up the rest of the flag!

**The Flag:** h@CkRuSH2O26{hls_d4sh_m4n1f3st} (and yep, keeping that 'O' in mind for the wrapper!)

---

## 6. Farewell (OSINT / Forensics)

**The Mission:**
We were on a digital scavenger hunt. The goal was to track down the exact start date and time of a farewell event for a former ISTF member back in July 2018. Once found, we had to convert that specific time into a Unix Epoch timestamp. (The challenge also came with a hilarious disclaimer telling us not to harass the actual ISTF staff because they had no idea what was going on.)

**The Trail:**
The prompt mentioned that right before the event, the target was working on a "guideline document." A bit of sleuthing led to a specific PDF hosted on the IITGN network: a Google Calendar Room Booking Guide dated July 2018.

**The Solution:**
Checking out that document gave away the exact time of the event. I won't spoil exactly where it was hidden in the file—some secrets are best left to the imagination! Once I had the date and time, grabbing the Unix timestamp was a breeze.

**The Flag:** HRCTF{1531737000}

---

## 7. Captain (OSINT & Geo-Location)

**The Setup:**
We were sent on a hunt to find a "mysterious message" for someone named Captain, starting with nothing but a LinkedIn profile link. We also got a cryptic hint about knowing where but not exactly where, and to "look where images come to life."

**Following the Breadcrumbs:**
I checked out the LinkedIn profile and found a post containing a video. The catch? The video was playing in reverse. Once I scrubbed through it backwards (to play it forwards), a set of GPS coordinates popped up on the screen.

**The Map Hunt:**
I plugged those coordinates into Google Maps, and it pinned a very specific location: Art@IITGN.

**The Final Clue:**
Knowing the location was only half the battle; the hint mentioned images. I went to the Google Maps page for Art@IITGN and started clicking through the users who had left reviews or uploaded pictures (classic user enumeration). Eventually, I tracked down a specific user who had uploaded photos of the spot. Hidden right there in their uploaded images was the final clue we needed.

**The Flag:** HRCTF{L00k_f0r_th3_3y3}

---

## 8. Hidden Signal (Text Steganography)

**The Setup:**
This one was a fun little puzzle. We were given a cheesy, romantic paragraph and told that someone was trying to sneak an 8-digit secret code past the "administration" by hiding it inside the text.

**The Trick:**
I stared at the words for a bit, looking for hidden acrostics or ciphers, but the words themselves were just a distraction. The real secret was hiding in the whitespace between the words.

**The Solution:**
If you looked closely at the paragraph, the spacing between the words was intentionally inconsistent. It was a classic binary encoding trick hidden in plain sight.

I mapped out the rule: every normal, single space counted as a 0, and every double space counted as a 1. By reading through the text and jotting down the 0s and 1s for every gap, I extracted a long binary string. From there, it was just a matter of dropping that binary sequence into a converter and translating it back to standard decimal. The result popped out as a perfect 8-digit integer!

**The Flag:** HRCTF{39909566}

---

## 9. Happy Birthday (Windows Forensics)

**The Setup:**
The backstory here was that "Mizi" tried to throw together a birthday website for her bestie, but she didn't secure her virtual machine properly. We were handed a Google Drive link containing the VM and a password (12345678). The first objective was pure digital forensics: find the exact epoch timestamp of when the system's last shutdown started.

**The Investigation:**
I booted into the VM and went straight to the Windows Event Viewer. Windows logs practically everything, but navigating the noise is the real challenge. I was hunting for shutdown-related Event IDs.

**The Trap:**
I started with the usual suspects. I checked Event ID 1074 (which logs when a user or process initiates a shutdown) and Event ID 6006 (which logs when the Event Log service stops, basically meaning the machine is off). I grabbed the timestamps from those events, converted them, and confidently submitted them. Both were wrong.

**The Realization:**
I had to re-read the prompt carefully: it asked for when the shutdown started. I went back to the logs and dug around until I found Event ID 109. This specific ID is logged by the kernel the exact moment it triggers the shutdown sequence. I pulled the timestamp from the most recent 109 event, ran it through an epoch converter, and submitted it. Bingo.

**The Flag:** HRCTF{1765547079}

---

## 10. The Bug (Git Forensics)

**The Setup:**
We're still in Mizi’s VM for this one. The premise is that she accidentally pushed a malicious commit to her "WorldCollapsing" website repository. Our job was to find two things: the name of the malicious file and the full ID of the commit that introduced it.

**The Extraction:**
First hurdle: the VM didn't even have Git installed, which made analyzing a repo pretty tough. Instead of installing tools on the target machine, I used Wormhole to zap the entire repository directory over to my local setup so I could tear it apart comfortably.

**Finding the Malware:**
I started poking around the repo files and noticed a suspicious configuration file located at .cursor/mcp.json. It was rigged to call a file named 31.jpg.ps1 from the images folder. A PowerShell script masquerading as a JPEG? Huge red flag. I opened it up, and sure enough, it wasn't a picture—it was a nasty little script packing a triple Base64-encoded payload designed to decode and execute itself.

**The Git Nightmare:**
Finding the file was the easy part; finding the commit was a headache. I checked git reflog and saw that someone had used filter-branch to rewrite the repository's history and cover their tracks. Standard commands like git log, git fsck, and git show-ref were completely useless. The commit was buried deep.

**The Brute Force:**
Since the normal paths were dead ends, I had to dig into the raw Git objects. I ran git rev-list --objects --all to dump a massive list of literally everything in the repo. From there, it was a manual grind—running git show on the hashes one by one until I finally struck gold. I found the exact commit that spawned the fake image file.

**The Flag:** HRCTF{31.jpg.ps1_c0df0ebeb988e991418029e3021fb7f8542068b2}

---

## 11. CVE (MCP Poisoning)

**The Setup:**
Following up on the last challenge, we already knew Mizi's repo had a nasty file (31.jpg.ps1) hidden in it. But the next step was to figure out exactly how that file was being executed by the system and to map that behavior to a specific, real-world CVE (Common Vulnerabilities and Exposures).

**The Smoking Gun:**
I went back to that .cursor/mcp.json file. Inside, I found the exact execution mechanism. The configuration was explicitly telling the system to run PowerShell, bypass all execution policies (-ExecutionPolicy Bypass), and point straight at our fake image script.

**The Realization:**
The actual vulnerability wasn't just the PowerShell script itself. The real flaw was that a supposedly "trusted" configuration file could be modified to automatically trigger attacker-controlled code without any validation. It didn't check the file type, it didn't check the source, and it blindly allowed the execution policy bypass.

**Pinning it Down:**
This specific behavior is a textbook example of "MCP (Model Context Protocol) poisoning" or configuration injection. Armed with that knowledge, I started looking for recent CVEs tied to this exact attack pattern. It perfectly matched CVE-2025-54135 (a known MCP poisoning vulnerability).

**The Flag:** HRCTF{CVE-2025-54135}

---

## 12. Buried (Steganography)

**The Setup:**
We were handed a PDF file that looked like absolute garbled nonsense, along with a cryptic warning that "Not everything is as it appears!" Since this fell under the Steganography category, it was time to put on the forensic hat.

**The Hunt:**
When dealing with suspicious PDFs, there's a standard checklist of tricks to run through. I was mentally preparing to dig deep: looking for hidden text layers (white text on a white background), trying to extract embedded files, or running command-line tools like strings and binwalk to carve out hidden data payloads.

**The Solution:**
Before bringing out the heavy machinery, though, it's always best to check the absolute basics first. I started by simply inspecting the file's metadata using the pdfinfo file.pdf command in the terminal.

Turns out, the flag wasn't "buried" very deep at all! I didn't need to carve or decode anything. Right there in the basic metadata output, sitting totally exposed in the Keywords field, was the flag. A nice, quick win!

**The Flag:** HRCTF{h4ck3r_bh41_h4ck3r}

---

## 13. D4ddies (Image Steganography)

**The Setup:**
We were given a Google Drive link to an image file (IndianFlag.png) with the simple instruction to "Read the image." This immediately screamed image steganography.

**The Process:**
When it comes to PNG files and hidden text, there's no need to overcomplicate things right out of the gate. I went straight for zsteg, which is basically a magic wand for detecting hidden data in PNG and BMP files.

I fired off the command zsteg -a IndianFlag.png in my terminal. The -a flag tells the tool to try everything—checking all the different color channels, Least Significant Bit (LSB) combinations, and bit orders to see if anything shakes loose.

**The Payload:**
zsteg spit out a decent chunk of data, but scanning through the noise, one specific line stood out like a sore thumb. Hidden inside the b1,rgb,lsb,xy pattern was a perfectly readable, human-text string. No heavy decryption or password cracking required!

**The Flag:** Greatest-Technical-Secretary-Chandrabhan-Patel