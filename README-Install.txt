SOCIAL AUDIT COMPREHENSIVE CHECKLIST
GitHub Pages repository package

REVISED BUILD
This revision addresses the requested corrections:
1. The 12-month audit scope generates month options for the three sampled-month dropdowns. Each sampled month has a classification dropdown: Recent Month, Peak Month, Non-Peak Month, or Random Month.
2. Checklist entry fields, auditor remarks, and evidence panels remain hidden until Yes or Partial Yes is selected. This also applies to Dormitory and the four independent information sections.
3. Auditor Remarks appear after the question's entry fields.
4. Q42 generates 12 monthly entries for ESI and 12 for EPF based on the audit scope.
5. Q72 and Dormitory D8 allow additional equipment entries.
6. Free-text checklist fields use wrapping text areas so entered content remains visible.
7. Dormitory questions include the entry fields specified in the supplied Word checklist.
8. Youngest Employee Date of Joining and Date of Birth use date pickers; ages are calculated against Date of Joining and Audit Start Date.

INSTALLATION
1. Extract this ZIP file.
2. Create a new public GitHub repository named Social_Audit_Comprehensive_Checklist.
3. Upload all files and folders from this package into the repository root (not the enclosing folder).
4. Open repository Settings > Pages.
5. Select Deploy from a branch, choose main and /(root), then Save.
6. Open the published GitHub Pages URL.

DATA AND PRIVACY
- No login, Supabase, or backend database is used.
- Audit data and evidence are stored locally in the browser/device.
- Use JSON backup and restore to move or protect audit data.
- Data does not automatically synchronize across devices.
- GitHub Pages is public static hosting; anyone with the URL can open the application.

TESTING NOTE
The inline JavaScript has been syntax-checked. Please test the complete workflow in your target desktop and mobile browsers before using this build for live audits, especially large evidence uploads, PDF printing, and backup restoration.


Repository files required at the root:
- index.html
- manifest.webmanifest
- sw.js
- README-Install.txt
- icons/icon-192.png
- icons/icon-512.png


LATEST UPDATE – REPEATING ROW SERIAL NUMBERS
- Point 19 shift rows are numbered Shift No. 1, Shift No. 2, etc., based on the selected shift count.
- Repeating rows in Points 23, 24, 30, 33, 39, 45, 57–62, 66–68, 79, 80, 86 and 87 show serial numbers and renumber after rows are added or removed.
- Points 48, 51, 52, 53 and 54 show Meeting No. for each meeting.
- Point 71 and Dormitory Point D7 show Drill No. for each drill.
- Point 72 and Dormitory Point D8 display fire-safety equipment as individual numbered items, one below another. Additional equipment can still be added.
- Certification Details displays a serial number for each certification entry.

After replacing the files in GitHub, refresh the application. The service worker cache version has been updated to help browsers load the new version.
