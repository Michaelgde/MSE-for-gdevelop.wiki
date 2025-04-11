# Plugin Development Guide

Welcome to the plugin development guide for **MSE (Music Sheet Editor)**!

This guide will help you make your own plugins for MSE (Music Sheet Editor). This wiki contains the best practices, handy tips, and detailed examples ranging from simple setups to more advanced concepts.

---

## Table of Contents

- [Plugin Structure](#plugin-structure)
- [Getting Started](#getting-started)
- [Writing Your First Plugin](#writing-your-first-plugin)
  - [Types of Plugins](#types-of-plugins)
  - [Background Plugin](#background-plugin)
  - [Menu Based Plugins](#menu-based-plugins)
- [Advanced Topics](#advanced-topics) *(coming soon)*
- [FAQ](#faq) *(coming soon)*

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

## Writing Your First Plugin

While writing your first plugin, you gotta make sure that you know **GDJS (GDevelop JavaScript API)** since this software is built using **GDevelop**.

**Check out the GDJS docs here:** 
- [https://docs.gdevelop.io/GDJS%20Runtime%20Documentation/modules/gdjs.html](https://docs.gdevelop.io/GDJS%20Runtime%20Documentation/modules/gdjs.html)

Even if you don't know much about the API, you should at least grasp the basics of **JavaScript**.

---

### Types of Plugins

When you're making a plugin, it usually falls into one of these two categories:

- **Menu-Based Plugin**  
  Plugins that show up in the interface (like buttons or tools) and perform tasks when the user interacts with them.

- **Background Plugin**  
  These plugins run silently in the background and perform tasks automatically, like analyzing the chart or modifying data behind the scenes.

or maybe even a hybrid of both the categories but, you only have to know the above ones because both requires different approaches with the menu based plugin being the most hardest compared to the background based plugin.

--- 

### Background Plugin

Let's start off with the **Background Plugin** since its the easier one to implement. It only runs in the background and performs a specific task when the conditions are met. 

Here is an example of a background plugin made by **Michael**:

```js
if(runtimeScene.getOnceTriggers().triggerOnce(1)){
    registerTxt('event_display',true,false,30)
    runtimeScene.createObject('event_display').setPosition(415,34)
    runtimeScene.getObjects('event_display')[0].setLayer('Layer')
}
runtimeScene.getObjects('music_container').forEach(obj=>{if(gdjs.RuntimeObject.collisionTest(obj,runtimeScene.getObjects('play_node')[0],true)){
    runtimeScene.getObjects('event_display')[0].setString(obj.getVariables().get('data').getAsString())
}})
```
> `see events` plugin source code made by Michael

### Menu Based Plugins