# File Content Explorer Desktop Light
Evaluation version of powerful, multi-lingual file manager and viewer designed for power users, developers, and security analysts. This portable version is built with C# Native AOT, making it extremely lightweight, lightning-fast, and standalone.

It specializes not just in browsing files, but in **deep inspection and side-by-side comparison** of advanced file types.

---

## 🚀 The Ultimate Sandbox Tool
Unlike the Microsoft Store version, **this portable version runs seamlessly inside the Windows Sandbox** and other restricted environments. 
* Inspect, hash, and preview suspicious or isolated files safely inside your sandbox without any installation.
* Zero external dependencies—runs directly from a USB stick or a temporary folder.

---

## ✨ Key Features & Deep Inspection

*   **Advanced File Previews & Detail Views:** Inspect structures directly inside the manager:
    *   *Documents:* MS Office, OFD, PDF, RTF, XPS, eBooks.
    *   *Code & Data:* Formatted Markdown, JSON, XML, XHTML, CSV, TSV, INI, TOML, YAML, and plain text.
    *   *Media & Archives:* Images, videos, ZIP files.
*   **Built-in Hex Viewer & Comparison:** 
    *   View any file in raw Hex format.
    *   **Side-by-side Hex comparison** (Completely unlimited in this version!).
*   **File & Archive Comparison:** 
    *   Compare any text-based files (excluding PDF) in plain text, line-by-line, with color-coded differences and automatic line alignment.
    *   Compare **ZIP archives** by detecting binary differences between matching file names.
*   **Flat Folder View:** Display all files across subdirectories in a single, flat list (with built-in item limits and duplicate filename warnings).
*   **Advanced File Operations:**
    *   *Quick Share:* Automatically compress selected files and folders into a ZIP archive and attach it directly to your chosen app.
    *   *Folder Mirroring & Backup:* Synchronize directories with `robocopy`-style precision (`/E` and `/MIR` modes).
    *   *Batch Folder Creation:* Create up to 100 directories at once from a text list, using leading spaces to define folder hierarchy.
    *   *Smart Extension Detection:* Automatically detect and rename file extensions for supported file types by analyzing the actual file content.
*   **Advanced Search & Saved Filters:**
    *   Filter files by standard attributes or full-text content (including **Regex**, excluding PDFs) and save unlimited custom filter presets.
    *   Matched terms are automatically highlighted upon opening, with built-in search available directly inside both text previews and the Hex viewer.
*   **Extensive Customization:** Tailor the interface and viewer behavior—switch between content thumbnails and file-type icons, toggle text word-wrap, or adjust chunk/block sizes for loading large text files and PDFs.
*   **Security & VirusTotal Integration:** 
    *   Generate SHA256 hashes for any file.
    *   Upload files directly to **VirusTotal** to check for malware with one click.
*   **Unique Folder Content Hashing:** Generate a combined SHA256 hash for entire directory structures. Compare two folders instantly based on content, **regardless of file names or subfolder structures**.

---

## 📥 Download & Evaluation Limits

This repository hosts the **Free Evaluation & Portable Version** of the app. It writes all settings and filters into its own directory (XML files) and does not touch your Windows Registry.

| Feature | Portable Evaluation Version | Full Version (Microsoft Store) |
| :--- | :--- | :--- |
| **Windows Sandbox Support** | ✅ Yes (Fully Supported) | ❌ No (Store Restrictions) |
| **Hex Viewer & Hex Compare** | ♾️ Unlimited | ♾️ Unlimited |
| **VirusTotal & Folder Hashing** | ♾️ Unlimited | ♾️ Unlimited |
| **Files visible per Folder** | ⚠️ Max. 5 files | ♾️ Unlimited |
| **Office/Code Preview & Diff** | ⚠️ Max. 50 lines | ♾️ Unlimited |
| **Updates** | 🔄 Manual Download | 🚀 Automatic via Store |

### How to run:
1. Go to [Releases](https://github.com) and download the latest `.zip` file.
2. Extract the ZIP file to any folder or USB drive.
3. Launch the `.exe` file. *(Note: Since this portable version is not digitally signed, Windows SmartScreen may show a warning on the very first launch. You can safely click "More info" -> "Run anyway").*

---

## 💎 Get the Full Version
If you need to manage large directories without the 5-file limit, or need full-length document previews and file comparisons, please support the development by getting the Full Version:

👉 **[Download the Full Version from the Microsoft Store](https://www.microsoft.com/store/apps/9PPHPDWBZ16N)**

*The Full Version includes automatic updates, supports the developer, and removes all view/line limitations.*  
💡 Note on Screenshots: The detail views below show two separate instances of the app opened side-by-side to showcase more features and formats at once.

---

## 📸 Application Screenshots & File Views
*Click on an image to view it in full resolution (1920x1080).*

<table>
  <tr>
    <td width="50%">
      <p align="center"><b>Main Overview & Dashboard</b></p>
      <a href="images/Overview.png" target="_blank"><img src="images/Overview.png" width="100%"></a>
    </td>
    <td width="50%">
      <p align="center"><b>Excel Viewer</b></p>
      <a href="images/Excel.png" target="_blank"><img src="images/Excel.png" width="100%"></a>
    </td>
  </tr>
  <tr>
    <td>
      <p align="center"><b>JSON Inspector</b></p>
      <a href="images/JSON.png" target="_blank"><img src="images/JSON.png" width="100%"></a>
    </td>
    <td>
      <p align="center"><b>Markdown Preview</b></p>
      <a href="images/Markdown.png" target="_blank"><img src="images/Markdown.png" width="100%"></a>
    </td>
  </tr>
  <tr>
    <td>
      <p align="center"><b>Open Document Format</b></p>
      <a href="images/OpenDocumentFormat.png" target="_blank"><img src="images/OpenDocumentFormat.png" width="100%"></a>
    </td>
    <td>
      <p align="center"><b>PowerPoint Viewer</b></p>
      <a href="images/PowerPoint.png" target="_blank"><img src="images/PowerPoint.png" width="100%"></a>
    </td>
  </tr>
  <tr>
    <td>
      <p align="center"><b>XHTML Viewer</b></p>
      <a href="images/XHTML.png" target="_blank"><img src="images/XHTML.png" width="100%"></a>
    </td>
    <td>
      <p align="center"><b>XML Deep Inspection</b></p>
      <a href="images/XML.png" target="_blank"><img src="images/XML.png" width="100%"></a>
    </td>
  </tr>
</table>
