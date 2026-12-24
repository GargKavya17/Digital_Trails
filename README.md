![Digital Trails • NIST CFReDS Hacking Case • 24 seconds between Prefetch records](case.svg)

<div align="center">

### 🔎 Trace the activity · Connect the evidence · Test the conclusion

**887 web history records** · **81 program execution records** · **10,574 keyword hits**

[The timeline](#timeline) · [Evidence review](#evidence) · [Reproduce the analysis](#review) · [View CSV](timeline.csv)

</div>

---

## 🕵️ What happened in 24 seconds?

At **20:42:11**, Windows recorded the NetStumbler installer. At **20:42:35**, it recorded NetStumbler itself. Hours earlier, the browser had left a trail back to the software’s website.

Was someone just browsing, or did the program actually run?

**Digital Trails** examines a Windows XP disk image from the NIST CFReDS Hacking Case using Autopsy. The key was finding two kinds of evidence that answer different questions. Browser history shows web activity. Windows Prefetch provides evidence of program execution.

<a id="timeline"></a>

## 🕒 August 27, 2004 · The evidence timeline

All times use **IST as displayed in the Autopsy export**. They have not been converted to the computer’s local time.

| Time | Autopsy source | Observation |
|---|---|---|
| 15:09:47 | Web History | A record points to the NetStumbler homepage. |
| 20:42:11 | Run Programs · Prefetch | An installer entry appears as `NETSTUMBLERINSTALLER_0_4_0.EX`. |
| 20:42:35 | Run Programs · Prefetch | `NETSTUMBLER.EXE` appears with a reported count of 1. |

**Finding:** The Prefetch records support the conclusion that the installer and application ran in close succession. The browser record adds context, but it cannot establish where the installer came from.

**Still unknown:** Who launched the program? Was a wireless network scanned? Did anyone gain unauthorized access? These three records alone cannot answer those questions.

<a id="evidence"></a>

## 🧩 What else was in the report?

| Artifact category | Records | How to interpret the count |
|---|---:|---|
| Keyword hits | 10,574 | Search matches can repeat across files. |
| Web history | 887 | Embedded resources and duplicate entries can inflate visit counts. |
| Run programs | 81 | A single Prefetch entry can reflect multiple runs. |
| Shell Bags | 51 | Folder activity offers clues about navigation. |
| Installed programs | 32 | Installation alone does not establish execution. |
| Extension mismatches | 9 | File type discrepancies warrant manual review. |
| USB device attached | 1 | The entry identifies a root hub. It does not establish removable storage use. |

<details>
<summary><strong>🧠 Why the 24-second gap matters</strong></summary>

The short interval connects two closely related programs. A plausible explanation is that the installer launched the application automatically. A manual launch is also possible. Distinguishing those possibilities would require additional evidence such as parent-process records.

</details>

<a id="review"></a>

## 🧪 Reproduce the analysis

1. Locate the **Hacking Case** in the [NIST CFReDS collection](https://cfreds.nist.gov/).
2. Add the training disk image to [Autopsy](https://www.autopsy.com/) and run the Recent Activity module.
3. In **Web History**, filter for `netstumbler.com`. Separate homepage entries from supporting resources.
4. In **Run Programs**, filter for `NETSTUMBLER` and verify that both entries cite Prefetch.
5. Check the time zone, compare the timestamps with [timeline.csv](timeline.csv), and calculate the interval between the two execution records.

---

### 📁 About this repository

This is a curated case study based on an Autopsy HTML export of the **NIST CFReDS Hacking Case**. The counts come from the report navigation. The CSV contains three selected observations. The original disk image and raw report are excluded to avoid redistributing personal identifiers, cookies and unrelated browsing records.

**Portfolio · [Kavya Garg](https://github.com/GargKavya17)**

> A timestamp tells you when. It takes more evidence to say who or why.
