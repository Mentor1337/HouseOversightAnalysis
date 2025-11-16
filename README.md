# Epstein Document Analysis – Living Notes

This is a **living document**. It will be updated as analysis progresses and new information is uncovered.

**Rule #1:** ANY AND ALL names or references MUST be tied to:
- **Specific context** (what the document actually says), and  
- **Precise location** (file path + line reference)

No exceptions.

---

## ⚠️ Critical Disclaimer – Read This First

- **Being listed here does NOT imply guilt, criminal behavior, or even personal involvement.**  
  A name can appear in:
  - a contact list  
  - a third-party allegation  
  - a news article  
  - financial records  
  - hearsay quoted in someone else’s document  

- **Context is everything.**  
  Do not treat this README as a meme list of “everyone involved.” Read the actual documents and understand *how* and *why* a name appears.

- **Use your brain, not just your outrage.**  
  Don’t be one of those surface-level people who sees a name and immediately jumps to conclusions. Practice **critical thinking** and **basic media literacy**.

- **Verify the source yourself.**  
  Take 2 minutes and:
  - Open the referenced document  
  - Go to the cited line / page  
  - Read the surrounding paragraphs  

- **All documents are public.**  
  These files come from the **House Oversight Committee** releases.  
  This list focuses on the **new ~20,000 documents** in this dataset. I do plan to expand analysis to the full set over time.

---

## Methodology (Initial Sweep)

For the first pass:

1. Parsed every text document under `TEXT/`  
2. Ran a regex sweep to capture capitalized name pairs  
3. Filtered down to widely known public figures  
4. Manually reviewed each hit in its **original file** to capture:
   - narrative context  
   - who is speaking  
   - whether the reference is first-hand, second-hand, media reporting, etc.

What you see below is **not exhaustive**, but it’s a structured starting point for further, deeper work.

---

## Famous & Powerful Individuals Referenced in the Dataset

### Jeffrey Epstein

- `TEXT/001/HOUSE_OVERSIGHT_010560.txt:34` – Legal letter explaining that counsel represents a model pursuing child sexual-abuse claims against Epstein, establishing the core allegations.  
- `TEXT/001/HOUSE_OVERSIGHT_010560.txt:72` – The same affidavit recounts her first contact with him at age sixteen and notes how he bragged about knowing President Clinton.  
- `TEXT/001/HOUSE_OVERSIGHT_010735.txt:57` – Alan Dershowitz’s motion describes Epstein’s butler purloining an address book that contains names of influential people and becomes an exhibit in the litigation.  
- `TEXT/001/HOUSE_OVERSIGHT_010735.txt:195` – Court filings reference Epstein’s own lawsuits against former associates, underscoring the breadth of parallel civil actions.  
- `TEXT/002/HOUSE_OVERSIGHT_031786.txt:3` – Email traffic shows Epstein receiving real-time political briefings (here on Mueller and President Trump), demonstrating his continued engagement with powerful circles.  

### Ghislaine Maxwell

- `TEXT/001/HOUSE_OVERSIGHT_010566.txt:469` – Jane Doe 102’s complaint asserts that Maxwell recruited her at age 15, trafficked her internationally, and forced sex acts alongside Epstein.  
- `TEXT/001/HOUSE_OVERSIGHT_010566.txt:537` – Depositions cited in the filing state Maxwell helped manage Epstein’s companies and finances, tying her to the operational side of his enterprise.  
- `TEXT/001/HOUSE_OVERSIGHT_010477.txt:70` & `TEXT/001/HOUSE_OVERSIGHT_010477.txt:112` – Photo plates document Maxwell appearing with Epstein at Mar-a-Lago and New York charity events, illustrating the social settings in which she moved.  

### Donald Trump

- `TEXT/001/HOUSE_OVERSIGHT_010486.txt:362` – Vanity Fair excerpt recounts how Trump was among the prominent guests dining at Epstein’s Manhattan townhouse as the magazine probed his lifestyle.  
- `TEXT/001/HOUSE_OVERSIGHT_010566.txt:225` – Litigation exhibits list Trump in Epstein’s seized message pads and contact directories.  
- `TEXT/001/HOUSE_OVERSIGHT_010566.txt:658` & `TEXT/001/HOUSE_OVERSIGHT_010566.txt:676` – Plaintiffs detail why they noticed Trump for deposition: repeated phone calls to Epstein’s Palm Beach mansion, appearances in flight logs, and a reported ban from Mar-a-Lago after a complaint involving a minor.  

### Bill Clinton

- `TEXT/001/HOUSE_OVERSIGHT_010560.txt:75` – Victim affidavit recounts Epstein name-dropping Clinton as a close friend who could help her immigrate, showing how the former president was used to build trust.  
- `TEXT/001/HOUSE_OVERSIGHT_010566.txt:631` & `TEXT/001/HOUSE_OVERSIGHT_010566.txt:651` – Plaintiffs justify seeking Clinton’s deposition based on flight logs, contact data (21 phone numbers), and reports that he accompanied Epstein and Maxwell on overseas trips.  
- `TEXT/001/HOUSE_OVERSIGHT_010887.txt:25` & `TEXT/001/HOUSE_OVERSIGHT_010887.txt:41` – Dershowitz’s motion requests permission to alert authorities to Virginia Roberts’s sworn statements about Clinton visiting Little St. James, citing a Louis Freeh FOIA inquiry that found no Secret Service records of such a trip.  

### Hillary Clinton

- `TEXT/001/HOUSE_OVERSIGHT_010609.txt:17` & `TEXT/001/HOUSE_OVERSIGHT_010609.txt:152` – A Bank of America FX strategy note models the Mexican peso’s value on the probability of her winning the 2016 election, highlighting her perceived impact on markets.  
- `TEXT/002/HOUSE_OVERSIGHT_031834.txt:67` & `TEXT/002/HOUSE_OVERSIGHT_031834.txt:100` – News articles describe her oversight of Middle East diplomacy, including praising envoy George Mitchell and warning China about the Arab Spring’s momentum.  
- `TEXT/002/HOUSE_OVERSIGHT_032238.txt:6` – Email from journalist Michael Wolff to Epstein advises that “the Hillary campaign [is] digging deeply,” indicating her staff’s oppo-research interest in Epstein’s ties to Trump.  

### Prince Andrew

- `TEXT/001/HOUSE_OVERSIGHT_010486.txt:84` – The widely circulated photograph of Prince Andrew with Virginia Roberts and Ghislaine Maxwell appears as part of the evidentiary record.  
- `TEXT/001/HOUSE_OVERSIGHT_010486.txt:209` – Narrative recounts Andrew strolling through Central Park with Epstein even after the Palm Beach investigation began, underscoring continued association.  
- `TEXT/001/HOUSE_OVERSIGHT_010735.txt:124` & `TEXT/001/HOUSE_OVERSIGHT_010735.txt:145` – Dershowitz’s filing argues that the allegations naming Andrew in Jane Doe #3’s joinder motion were sensational additions meant for the media rather than relevant to the CVRA case.  

### Alan Dershowitz

- `TEXT/001/HOUSE_OVERSIGHT_010486.txt:477` & `TEXT/001/HOUSE_OVERSIGHT_010486.txt:483` – Epstein is described pressuring hedge fund manager Orin Kramer to make Dershowitz whole on an investment, reflecting their close financial ties.  
- `TEXT/001/HOUSE_OVERSIGHT_010486.txt:957` & `TEXT/001/HOUSE_OVERSIGHT_010486.txt:1042` – Prosecutors note Dershowitz’s submissions and negotiation tactics during the state plea discussions.  
- `TEXT/001/HOUSE_OVERSIGHT_010735.txt:13` – Dershowitz’s own motion to intervene details why he sought to strike accusations made against him in the CVRA filings.  

### Steve Bannon

- `TEXT/001/HOUSE_OVERSIGHT_015032.txt:2132` – Political essay quotes Bannon insulting Speaker Paul Ryan and plotting to unseat him, highlighting his influence inside the Trump-era conservative movement.  
- `TEXT/001/HOUSE_OVERSIGHT_017827.txt:3` & `TEXT/001/HOUSE_OVERSIGHT_017827.txt:7` – Email thread shows Epstein and Bannon coordinating on a Netflix project about Epstein, indicating direct communication.  

### Michael Wolff

- `TEXT/002/HOUSE_OVERSIGHT_032229.txt:13` – Wolff warns Epstein that CNN planned to ask Donald Trump about their relationship and suggests letting Trump “hang himself,” demonstrating Wolff’s advisory role.  
- `TEXT/002/HOUSE_OVERSIGHT_032239.txt:14` – Another Wolff email flags that the New York Times and the Hillary campaign were investigating Epstein’s ties to Trump and mentions a same-day meeting with Ehud Barak.  
- `TEXT/001/HOUSE_OVERSIGHT_011908.txt:617` – Media reporting includes Wolff among Epstein’s social circle, underscoring the journalist’s proximity.  

### Lawrence Krauss

- `TEXT/001/HOUSE_OVERSIGHT_011904.txt:1` – Krauss emails Epstein proposing a “men of the world” conference featuring Kevin Spacey, Bill Clinton, Al Franken, Woody Allen, and himself.  
- `TEXT/002/HOUSE_OVERSIGHT_032206.txt:18` – Internal messages describe Krauss seeking advice after his university’s diversity office notified him of a misconduct complaint, with Epstein looped into the response.  
- `TEXT/001/HOUSE_OVERSIGHT_011284.txt:20` – Conference roster places Krauss on the blue team for an AI cybersecurity exercise funded by Epstein, illustrating their academic collaboration.  

### Larry Summers

- `TEXT/001/HOUSE_OVERSIGHT_017771.txt:554` – Vanity Fair profile notes Epstein proudly carrying Harvard president Larry Summers’s commitment letter for the Epstein Program in Mathematical Biology.  
- `TEXT/002/HOUSE_OVERSIGHT_031800.txt:3` & `TEXT/002/HOUSE_OVERSIGHT_031800.txt:8` – Email exchange between Epstein and Summers speculates on President Trump’s mental state and references economic discussions involving Keyu Jin.  
- `TEXT/002/HOUSE_OVERSIGHT_032216.txt:1` – Summers asks Epstein “what happened?” after Trump staged a debate with Bill Clinton’s accusers, showing his awareness of Epstein’s political exposure.  

### Edward Snowden

- `TEXT/001/HOUSE_OVERSIGHT_019206.txt:2` – Edward Jay Epstein’s Wall Street Journal op-ed “The Fable of Edward Snowden” argues Snowden lied about his motives and enumerates his data theft.  
- `TEXT/001/HOUSE_OVERSIGHT_019477.txt:143` – Epstein’s book *How America Lost Its Secrets* details Snowden’s background, criminal charges, and the controversy surrounding his leaks.  

---

## Future Work

- Expand coverage beyond the initial ~20k-document subset  
- Add:
  - more individuals  
  - cross-references between cases  
  - timelines and relationship maps  
- Tighten the methodology and flag:
  - first-hand vs second-hand claims  
  - allegations vs confirmed facts  
  - media reporting vs sworn testimony  

Again: **do not treat this file as a replacement for reading the source documents.** It’s an index, not a verdict.
