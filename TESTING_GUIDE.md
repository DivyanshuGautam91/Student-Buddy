# 🧪 Testing Student Buddy

Follow these steps to load and test the extension locally in Chrome.

---

## 🔧 Step 1: Load Extension in Chrome

1. Open Google Chrome
2. In the address bar, go to:

   ```
   chrome://extensions/
   ```
3. Enable **Developer Mode** (top-right corner)
4. Click on **Load Unpacked**
5. Select the project folder (where `manifest.json` is located)

After this, you should see **Student Buddy** listed in your extensions.

---

## 🚀 Step 2: Try It Out

### 1. Open a Problem

Go to any supported coding platform, for example:

* https://leetcode.com/problems/two-sum/

---

### 2. Open the Extension Panel

* Click the **Extensions (puzzle icon)** in Chrome
* Select **Student Buddy**
* (Optional) Pin it for quick access

If the panel doesn’t open automatically:

* Right-click the extension icon
* Click **"Open Side Panel"**

---

### 3. Check Problem Detection

* At the top of the panel, you should see the detected problem name
* Example: `LeetCode: Two Sum`

If it shows *Detecting* or nothing:

* Refresh the page
* Or click the refresh icon inside the extension

---

### 4. Start Interacting

Try prompts like:

* "Give me a hint"
* "What approach should I use?"
* "Why is my logic failing?"

You should see a short delay followed by a guided response.

---

## ⚠️ Troubleshooting

**API Key Error**

* Make sure your API key is correctly added in `secrets.js`

**No Response / Connection Error**

* Check your internet connection
* Verify your API key is valid

**Changes Not Reflecting**

* Go to `chrome://extensions/`
* Click the refresh icon on the extension
* Reload the coding website

---

## 💡 Tip

If you're actively developing:

* Keep Chrome DevTools open
* Check console logs for debugging issues
