# Android Programming Virtual Lab (CT604A-N)

**Version 1.0 · All 23 practicals**  
**Created by [Sanjay Makwana](https://github.com/sunnymac)**

A free, open-source learning platform for Android Programming (Java + XML), designed for engineering students and faculty. It follows the CT604A-N syllabus and the companion lab manual. The browser models help students understand the concepts before implementing native Android apps.

## Live virtual lab

[Android Programming Virtual Lab](https://sunnymac.github.io/android-programming-virtual-lab/) — available once GitHub Pages is enabled on the repository.

Other educational projects by the author:
- [Python Programming Virtual Lab](https://sunnymac.github.io/python-programming-virtual-lab/)
- [Soft Computing Virtual Lab](https://sunnymac.github.io/soft-computing-virtual-lab/)

## How to use locally

1. Extract the ZIP into a folder.
2. Open `index.html` in a modern browser, or double-click `START_LOCAL.bat` on Windows.
3. Search for a practical, read the concepts and procedure, and explore Virtual Android Studio.
4. Complete the five guided experiments and ten-question quiz. A score of at least 8/10 and all five experiment checks are required for browser lesson completion.
5. Download the native source overlay, create the indicated Android Studio project, copy or merge the files, run on a device and capture your own output.

No npm, backend, account, external CDN, API key or Internet connection is needed for browser learning. To use a consistent local storage origin, optionally start a local server in the extracted folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`. File-URL localStorage behavior can differ by browser; progress export/import is provided within each lesson. The website works from a folder or from GitHub Pages with relative paths.

## Faculty Mode

Click **Faculty mode** in the header of the dashboard or any practical. It increases the font size and code readability for classroom/projector demonstrations. The theme and faculty preferences are stored locally. Use **Expand** in the virtual workspace for a larger teaching view, and **Print lesson** to print the learning content. Click the faculty button again to return to normal mode.

## Practicals

| No. | Experiment |
|---:|---|
| 1 | Hello World using string resources |
| 2 | Android Activity lifecycle |
| 3 | Button click events (three methods) |
| 4 | Arithmetic operations |
| 5 | Custom Toast, AlertDialog and Snackbar |
| 6 | Explicit Intent |
| 7 | Implicit Intent |
| 8 | UI controls |
| 9 | SQLite database CRUD |
| 10 | SMS sending methods |
| 11 | Plotting a location on Google Maps |
| 12 | GPS tracking |
| 13 | Student ListView with database helper |
| 14 | Custom ListView with images and text |
| 15 | AsyncTask and ExecutorService |
| 16 | SharedPreferences |
| 17 | Demo session management |
| 18 | Student CRUD using Fragment and database helper |
| 19 | Playing audio with Media3 |
| 20 | Playing video with Media3 |
| 21 | WebView |
| 22 | URLConnection and web services |
| 23 | Notifications |

## Included

- Searchable directory, consistent lesson navigation, light/dark themes and Faculty Mode.
- All 23 lessons: aim, concepts, guided execution sequence, step-by-step Android Studio procedure, file explorer, full code, debugging, output illustration, experiments, quiz, viva and completion tracking.
- Practical 1 retains the original editable XML workspace and fault injection. Practicals 2–23 use experiment-specific interactive browser models, read-only native code, a virtual device, Logcat and state inspector.
- 115 guided experiment checks, 230 quiz questions and 138 viva questions.
- Source ZIP for every practical, including explicit instructions for Gradle and manifest merge snippets. Synthetic practice audio and video are bundled with the corresponding native source overlays.
- Complete companion Word lab manual in `resources/`.
- Per-lesson progress export/import, print support and local completion tracking. Native execution confirmation is recorded separately.

## Publish on GitHub Pages

1. Create a public GitHub repository named `android-programming-virtual-lab` (or use an existing repository).
2. Extract the release ZIP. Upload **all extracted contents** to the root of your repository, keeping folder structure and `.nojekyll`. Do not upload the ZIP as the only file. `index.html` must be at the root, not inside another folder.
3. Commit the files to `main`.
4. Open **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
5. Once the deployment succeeds, open the GitHub Pages URL shown in Settings. No build workflow or paid service is required.

## Project structure

```text
index.html                  Dashboard
practical-1.html            Original interactive XML lesson
practical-2.html ... -23.html
assets/
  style.css                 Shared responsive styles
  common.js                 Theme, faculty and dashboard
  lesson.js                 Practical 1 implementation
  source.js                 Practical 1 source
  manual-data.js            Native code, procedures, references
  teaching.js               Concept and quiz data
  simulators.js             Experiment-specific browser models
  extended-lesson.js        Shared lesson renderer
  output/                   Expected output illustrations
  media/                    Generated sample audio and video
programs/                   23 source overlay ZIPs
resources/                  Companion manual
README.md
LICENSE
.nojekyll
START_LOCAL.bat
```

## Technical limitations and safe usage

This is **not a native Android emulator, Java compiler, APK generator or replacement for Android Studio**. The browser models simulate selected concepts; Java and XML source are reference material. The editable XML preview in Practical 1 supports a deliberately limited layout subset. The browser database and preferences are local demo data, not a real Android SQLite engine or secure login service. SMS, GPS, Google Maps, notifications and network responses are mocked; no real device services are invoked. WebView displays offline example content, not live websites. The audio and video models play actual locally bundled samples via HTML media elements. Some simulated controls and sample records are additional teaching aids and may differ from the supplied native app.

Native code follows the approved Java/XML manual, including required legacy methods and modern alternatives. Supported APIs are not described as deprecated just because a newer option exists. Source archives are **overlays**, not standalone Gradle projects: create the indicated Java Empty Views Activity first. Keep generated build files and themes; merge configuration snippets, add compatible AndroidX dependencies and sync. Native programs have not been compiled or executed in Android Studio for this release; verify them on a device. Check official documentation for current dependency versions and platform requirements. Maps SDK native access requires a restricted key and may require billing. SMS native testing requires a suitable device, permissions and consent and may incur charges. Output images are illustrative, not captured emulator screenshots.

Browser-content QA exercised the dashboard, faculty toggle, all five experiment checks and quiz grading for Practicals 2–23 in Chromium, with embedded assets and a test storage shim because direct local URL navigation was blocked in the test environment. The original pilot lesson was preserved. Actual GitHub Pages deployment has not been performed; normal navigation and persistent browser storage should be verified after upload.

## License and credit

Copyright © 2026 Sanjay Makwana. Released under the [MIT License](LICENSE). Free to use, study, modify and share in classrooms and elsewhere, provided the license and copyright notice are retained. This is an independent educational project; it is not affiliated with or endorsed by Google or Android.

If this lab helps you, please **star the repository**, share it with students and faculty, and suggest improvements through GitHub Issues. Contributions and corrections are welcome.
