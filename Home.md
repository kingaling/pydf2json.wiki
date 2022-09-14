# PyDF2JSON Wiki
As you have probably already read the README file on the code page, this wiki will serve to offer up some specifics on what this tool is actually doing and why I did things the way I did them.

### True Story
The most common malicious documents I see at work are PDF docs with phishing links inside them. Beyond that, there is nothing malicious about them at all which is why they routinely slip past just about all perimeter defense (MTAs, inline static and dynamic analysis appliances, etc). They are perfectly safe to open and read however... I wouldn't click any of the links in there if I were you. Not outside a sandbox anyway. Your average security appliance will stop such documents if the URL or domain is previously known to be malicious. Otherwise, your security appliances will happily deliver the phishing document to the end user. As a result of this, analysts are constantly having to run analysis on PDFs after-the-fact. Here's some of that analysis:
* Check hash of doc on VirusTotal
    * Not found? Upload for analysis.
        * Got positive hits? Why didn't my security appliance block this? Answer: your security appliance doesn't know everything VT knows. Sorry. Not all push button security is created equal.
* Not uploading for the sake of OpSec or got no hits? Time for a personal touch. Use PdfStreamDumper or Didier Stevens pdf-parser.py tool.
    * PdfStreamDumper shows 3 green-colored objects off to the left. Yup, there's links in there. Record, block, continue while cursing that you now have to go see if there was any traffic to those malicious links because I bet the email was delivered to more then just the 1 user you're looking at.
    * pdf-parser.py shows 5 links because 2 of them were inside a compressed object stream that PdfStreamDumper DID see however, didn't mark the object green because object streams already have a special color of blue. The analyst would have had to scroll through every object stream (but not too fast or they'll miss it) and look for any hyperlinks. However there is a thing in PdfStreamDumper that lets you just look for all URLs.

### Analyst Notes
Personally, I like pdf-parser.py. My SIFT Workstation was using an antiquated version of it for the longest time and it was irritating how it was breaking apart hyperlinks at every forward slash (/). Do yourself a favor and keep it updated. But there are things about it which make it "not" a good candidate for inline analysis.

In order to use pdf-parser.py you first look for suspicious objects. Typically people will use pdfid for this to see if there is any javascript, acroforms etc. Then the analyst would trace though any suspicious objects, following indirect references via an additional execution of the tool and so on. This is not going to fly for rapid inline analysis of PDF docs coming in through phishing emails. However you "could"... use it inline if all you were concerned about was strings.
The following command could conceivably be used on an object arriving via email:

`pdf-parser.py -w -f 1ae4993a61466346cc9ad02f10fbf90f13779b432352f9c56454ad179b32192b`

Run the output of that through some Yara, grep for strings you're concerned about, grep out hyperlinks and bounce them off your company's blacklist etc. That hash can be found on VT. It contains a windows launch command item with powershell. For the above file this is fine. There is basically nothing in that PDF except the malicious /OpenAction.

### A Better Mousetrap
What if I want to do more analysis that just analyze strings? This is where things get tricky. You have to know about a malicious string in the first place like in the event of a URL. You obviously can't classify a PDF as malicious just because it contains a hyperlink. But here is something I noticed during my many hours of analysis... Bad guys reuse PDFs. They can in fact get quite lazy. Example: 

A PDF rolls in with 4 hyperlinks in it. Only 1 is actually rendered to the user so what are the other 3 doing there? Answer: Nothing. They were being used during the attackers last campaign and rather than removing them, the attacker just updated the PDF with a new hyperlink, sometimes, placing the new one right over the top of the old one. If your security appliance has never seen any of those 4 hyperlinks before it will likely allow it to be delivered to the user. How about we do this.... (prepare yourself for outside-the-box thinking)

Compare the /Rect area of all the hyperlinks to see if any of them overlap another by at least 90%. Because if they do... I bet a hyperlink was placed directly over the top of another one. Combine that with the fact that the PDF is only 1 page and voila, we have a good candidate for non-delivery.

Show me a tool that does that, or that can do that on the fly with no interaction. (Yeah not even this one does that yet while I'm developing the code. Must ensure the parsing has been perfected first before I bother with that.) The /Rect data is not always stored in the same object as the hyperlink thanks to indirect referencing. When that is the case, the typical PDF analysis tool cannot associate a hyperlink with its corresponding rectangle. A better mousetrap needs to be built. This is just 1 example of why I wrote pydf2json but it IS the original reason. A PDF tool that can associate and relate all the spread out objects in a PDF would be awesome. Much more advanced analysis could be done, and done on the fly inside a security stack.

### Final Notes
As a final note on comparing my tool with other tools etc...
I routinely use pdf-parser.py and PdfStreamDumper for deep analysis. pydf2json is NOT for deep analysis. It is for rapid inline triage/analysis of incoming PDF documents coming in via methods like email. The pydf.py console script that accompanies the code is also for making quick decisions about the PDF should an analysts wish to to do so via the command line. If you goal is to do deep analysis like, deobfuscating java script, pydf2json is not the droid you are looking for, although, pydf2json will probably be able to tell you that said java code exists.

## The pydf2json.py module
Hit it: [pdf2json.py](https://github.com/kingaling/pydf2json/wiki/pydf2json.py)