# Plugin Development Guide

Welcome to the plugin development guide for **MSE (Music Sheet Editor)**!

This guide will help you make your own plugins for MSE (Music Sheet Editor). This wiki contains the best practices, handy tips, and detailed examples ranging from simple setups to more advanced concepts.

---

## Plugin Structure

Each plugin should follow this folder structure:

```
my-plugin/
├── script.js         # Main plugin logic
├── README.md         # The readme file of your plugin
└── info.txt          # This file should contain the version of your plugin usually in a format like `{"version":1.0}`
```

---

## Getting Started

1. Create a new folder in your `plugins/` directory.
2. Add the required files (`script.js`, `README.md` and `info.txt`).
3. Open your app, and open a project. Navigate to the 3 vertical dots on the top-right of the screen and click it and then click script. Copy-paste your script.js code into script textarea and close it. Now your plugin should be loaded into the tool.


![loadplugins](https://github.com/user-attachments/assets/4ea65542-e3a2-46f2-b560-cd8bfa98d501)

---
