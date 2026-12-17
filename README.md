# Privacy Policy for VideoGrab

**Last Updated:** December 2026

VideoGrab ("the Extension") is committed to protecting your privacy.

## 1. Data Collection
VideoGrab **does not collect, store, transmit, or sell** any personal information, browsing history, video URLs, or usage analytics.

## 2. Local Processing
All media detection, playlist parsing, and file downloads happen **100% locally inside your browser**:
- Detected media URLs are kept temporarily in memory per open tab and are cleared immediately when you navigate away or close the tab.
- User preferences (such as auto-naming files or showing the floating download button) are stored locally using `chrome.storage.local`.

## 3. Third-Party Services
VideoGrab does not communicate with any external analytics or advertising servers. Network requests are only made to:
- Media URLs you explicitly choose to download.
- Our license verification provider (Gumroad) **only** when you manually enter a Pro license key to activate VideoGrab Pro. Only the license key itself is sent for verification.

## 4. Permissions Used
- **`webRequest` & Host Permissions (`<all_urls>`):** Used locally to detect playable video files (MP4, WebM, HLS `.m3u8`) on the current webpage.
- **`downloads`:** Used to save downloaded video files to your device's Downloads folder.
- **`storage`:** Used to save your local extension settings.
- **`tabs`:** Used to associate detected videos with the active tab and open the built-in HLS downloader tab.

## 5. Contact
If you have any questions about this Privacy Policy, please contact the developer via the Chrome Web Store support page.
