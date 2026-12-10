# Assignment Document (original)

## Part A — Class notes (Bangla)

বাগ ফিক্সিং অ্যাসাইনমেন্ট: দেওয়া প্রজেক্টে অন্তত ২০+ বাগ খুঁজে ঠিক করতে হবে, নির্দিষ্ট ফরম্যাটে ডকুমেন্ট করতে হবে, এবং ফ্রন্ট এন্ড রিপো, ব্যাক এন্ড রিপো ও ডকুমেন্টেশন জমা দিতে হবে।

### অ্যাসাইনমেন্টের উদ্দেশ্য ও প্রজেক্ট

- কোম্পানিতে সাধারণত নতুন প্রজেক্ট না দিয়ে এক্সিস্টিং প্রজেক্টে বসানো হয়, তাই অন্যের কোড পড়া ও বাগ খোঁজার প্র্যাকটিস করানো হচ্ছে।
- দেওয়া হয়েছে তিনটি জিনিস: একটি মোটামুটি UI, ফ্রন্ট এন্ড গিটহাব রিপো ও ব্যাক এন্ড গিটহাব রিপো, সব JavaScript-এ।
- README-তে ব্যবহৃত টেকনোলজি, সেটআপ নির্দেশনা, .env এক্সাম্পল ও ডেমো ক্রেডেনশিয়াল দেওয়া আছে; ব্যাক এন্ডে থ্রি লেয়ার আর্কিটেকচার।
- প্রজেক্টে অন্তত ২০ থেকে ২০+ বাগ আছে; প্রত্যেকে অন্তত ২০টি করে খুঁজে পাবেন বলে আশা করা হচ্ছে।
- শুরুতে AI ব্যবহার না করার অনুরোধ, তবে ব্যবহার করলে সমস্যা নেই।

### বাগের ধরন

- মূলত দুই ধরনের: UI রিলেটেড বাগ এবং লজিক্যাল বাগ (UI বা কোড বেস দুই জায়গাতেই থাকতে পারে)।
- খোঁজার ক্ষেত্রগুলো:
  - UI/UX: ব্রোকেন UI, ইনকনসিস্টেন্সি, ওভারল্যাপিং, রেসপন্সিভনেস
  - ফাংশনাল: বাটন, ফর্ম, লিংক, নেভিগেশন, অথেন্টিকেশন/অথরাইজেশন
  - API ইন্টিগ্রেশন, ডাটা ভ্যালিডেশন ও হ্যান্ডেলিং (যেমন ১০ এর জায়গায় ১০০০)
  - ব্যাক এন্ড/ডাটাবেজের লজিক্যাল ও API এরর, পারফরমেন্স/স্কেলেবিলিটি
- পারফরমেন্সের উদাহরণ: ২ সেকেন্ডের API রেসপন্স ৭ সেকেন্ডে আসলে সেটাও বাগ।
- লগইন পেজ ও লগইনের পরের রাউটগুলো ঠিক কাজ করছে কিনা যাচাই করতে হবে; ব্যাক এন্ড ও ডাটাবেজে অবশ্যই বাগ আছে।

### বাগ ডকুমেন্টেশনের ফরম্যাট

প্রতিটি বাগের আলাদা ডকুমেন্টেশন হবে, এই অংশগুলো সহ:

- বাগ আইডি ও টাইটেল, আইডি BUG-001 থেকে শুরু
- রিপ্রোডিউস করার স্টেপস
- এক্সপেক্টেড ও একচুয়াল বিহেভিয়ার
- এভিডেন্স: স্ক্রিনশট বা স্ক্রিন রেকর্ডের ড্রাইভ লিংক
- সিভিয়ারিটি চার স্তরে: Critical, High, Medium, Low; নিজের মতামত অনুযায়ী ঠিক করবেন (যেমন লগইন কাজ না করা High)।
- ফিক্স ও ভেরিফিকেশনের বিবরণ দিতে হবে; কোড হলে সরাসরি পরিবর্তিত কোড যোগ করা যাবে।
- ডকুমেন্টে বাগগুলো প্রায়োরিটি অনুযায়ী সাজানো ভালো: Critical আগে, Low সবার নিচে।
- দেখানো টেমপ্লেটে এভিডেন্স অংশ নেই, তাই আলাদা করে যোগ করতে হবে।

### প্রশ্নোত্তর

- .env ভ্যালু লোকালি .env এক্সাম্পল অনুযায়ী সেট করতে হবে।
- ডাটাবেজ হিসেবে MongoDB কানেক্ট করতে হবে।
- বাগগুলো রিপোজিটরিতে সলভ করে দিতে হবে; জমা দেওয়া রিপো ফিক্সড অবস্থায় থাকবে।
- স্পেলিং মিস্টেকও বাগ হিসেবে গণ্য হবে।
- জমার ডেডলাইন এখনো ঠিক হয়নি; Speaker 3 একদিনে করা কঠিন বলে জানান।
- অ্যাসাইনমেন্টের লিংক অ্যানাউন্সমেন্টে থাকার কথা, Speaker 5 চ্যাটেও দিয়ে দিচ্ছেন।

### পরবর্তী পদক্ষেপ

- (রনি) অ্যাসাইনমেন্ট জমার ডেডলাইন জানিয়ে দেওয়া
- (সবাই) ফ্রন্ট এন্ড রিপো, ব্যাক এন্ড রিপো ও বাগ ডকুমেন্টেশন জমা দেওয়া; কোনো UI জমা নয়

---

## Part B — Official Task Overview (English)

### Objective

The objective of this task is to evaluate your ability to identify, reproduce, document, debug, and resolve real-world software bugs, as well as solve programming problems independently.
You must work with the provided project, identify existing issues, implement appropriate fixes, and submit your corrected code and documentation through your own GitHub repositories.

### 1. Part 1: Bug Bashing & Project Debugging

**Provided Resources**

- Live Project: https://course-master-front-end.vercel.app/
- Frontend Repository: https://github.com/Pullock4981/courseMaster_frontEnd
- Backend Repository: https://github.com/Pullock4981/courseMaster_Backend

**Task Requirements**

A. Project Setup
- Fork or clone the provided frontend and backend repositories.
- Set up both projects locally by following their respective setup instructions.
- Configure the required environment variables and dependencies.
- Run the application locally and verify that the frontend and backend communicate correctly.
- Explore the live application to understand its existing features and expected behavior.

B. Bug Identification
Perform systematic bug-bashing across the available application features. Check the following areas:
- UI/UX: Broken layouts, inconsistent styling, overlapping elements, and responsiveness issues.
- Functional Bugs: Buttons, forms, links, navigation, and user interactions that do not work correctly.
- Authentication & Authorization: Login, registration, protected routes, and role-based access, where applicable.
- API Integration: Failed requests, incorrect responses, loading states, and error handling.
- Data Validation: Missing validations, invalid inputs, and incorrect form submissions.
- Data Handling: Incorrect data display, missing records, and unexpected state changes.
- Backend & Database: API errors, incorrect business logic, and database-related issues.
- Performance & Stability: Unnecessary repeated requests, application crashes, and other reproducible performance issues.

Do not assume that every listed category contains a bug. Investigate the actual application and report only issues you can reproduce or substantiate.

C. Bug Report Documentation
- Create a Google Docs document containing all the bugs you identify.
- Every bug report must follow the structure provided in Section 2.
- Assign a unique ID to every bug.
- Include clear reproduction steps.
- Record the expected and actual behavior.
- Add screenshots or screen recordings where applicable.
- Specify the severity and priority of each issue.
- Document the fix and its verification status after resolving the bug.

D. Bug Fixing & Verification
- Fix the bugs you identify in the frontend and/or backend.
- Follow clean coding practices and maintain the existing project architecture where appropriate.
- Verify each fix locally.
- Test related functionality to ensure that the fix has not introduced a regression.
- Handle loading states, validation errors, API failures, and success states appropriately.
- Push the corrected frontend and backend code to your own GitHub repositories.
- **Important:** Do not modify the original repositories. Submit your own repositories containing the corrected code.

### 2. Bug Report Documentation Structure

Use this template for every reported bug in the Google Docs document. For each bug, include these 5 points:

1. **Bug ID & Title:** Unique ID and a short description of the issue.
2. **Location & Steps to Reproduce:** Affected page/feature and steps to reproduce the bug.
3. **Expected vs. Actual Result:** What should happen vs. what actually happens.
4. **Severity & Evidence:** Critical / High / Medium / Low, with a screenshot or error message if applicable.
5. **Fix & Verification Status:** Briefly describe the fix and mark the status as Fixed & Verified / Unresolved.

Example:
- Bug ID & Title: BUG-001 — Login button does not work.
- Location & Steps to Reproduce: Login page → Enter valid credentials → Click Login.
- Expected vs. Actual Result: The user should log in successfully, but nothing happens after clicking the button.
- Severity & Evidence: High — Attach a screenshot or relevant console error.
- Fix & Verification Status: Corrected the login handler and verified successful login. Status: Fixed & Verified.

Repeat this structure for every identified bug. Keep each report concise, clear, and reproducible.

### Bug Severity Guidelines

| Level | Meaning |
|---|---|
| Critical | A major feature is unusable, the application crashes, or there is a severe security issue. |
| High | An important feature fails or produces significantly incorrect behavior. |
| Medium | A feature works incorrectly, but a workaround exists. |
| Low | A minor UI issue or a low-impact functional inconsistency. |

### Bug Priority Guidelines

| Level | Meaning |
|---|---|
| P1 | Fix immediately. |
| P2 | Fix as soon as possible. |
| P3 | Fix when higher-priority issues are resolved. |
| P4 | Low urgency; fix when appropriate. |
