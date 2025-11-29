
**GuluCodeJr Development Roadmap & Reconstruction Guide**.

This document is designed for a Software Development Director to hand to a team to rebuild the project from scratch, iteration by iteration. It includes the **PRD**, the **AI Prompt** to generate the code, **Teaching Methods**, and **Testing Plans** for each version.

----------

# 📅 Phase 1: Foundation (v0.1.0)

**Goal:** Establish the core React architecture and ScratchJr-like UI without AI.

### 📄 PRD (v0.1.0)

-   **Objective:** Clone the visual layout of ScratchJr using modern web technologies.
    
-   **Core Features:**
    
    -   **Stage:** 4:3 aspect ratio area for rendering sprites.
        
    -   **Block Palette:** Left sidebar with tabs (Trigger, Motion, Looks) and draggable blocks.
        
    -   **Script Area:** Bottom area to drop blocks.
        
    -   **Sprite Selector:** Right sidebar to manage characters.
        
    -   **Tech Stack:** React, Tailwind CSS, HTML5 Canvas (or DOM manipulation).
        

### 🤖 Google AI Studio Prompt (Build Mode)

> "Create a React application using Tailwind CSS that replicates the UI of ScratchJr.
> 
> 1.  **Layout**:
>     
>     -   Left Sidebar: 'Block Palette' with tabs for categories (Trigger-Yellow, Motion-Blue, Looks-Purple).
>         
>     -   Center Top: 'Stage' (800x600px container).
>         
>     -   Center Bottom: 'Script Area' (Horizontal scroll).
>         
>     -   Right Sidebar: 'Sprite Selector' list.
>         
> 2.  **Data Structure**: Define a ProjectState interface containing a list of Sprite objects. Each sprite has x, y, and a list of ScriptBlocks.
>     
> 3.  **Interaction**:
>     
>     -   Clicking a block in the palette adds it to the active sprite's script.
>         
>     -   Clicking 'Start' runs the script (simple setTimeout loop affecting x/y).
>         
> 4.  **Files**: Create index.html, index.tsx, App.tsx, components/Stage.tsx, components/BlockPalette.tsx.
>     
> 5.  **Aesthetics**: Use rounded corners, large buttons, and colorful UI suitable for kids."
>     

### 🎓 Teaching Method

-   **Topic:**  **Component State & Props**.
    
-   **Lesson:** How to pass the sprites array down to the Stage to render them, and how to lift state up when a Block is clicked so the App component can update the Logic.
    

### ✅ Testing

-   Can I switch between tabs (Motion/Looks)?
    
-   When I click "Move Right", does a block appear in the bottom area?
    
-   When I click "Flag", does the square move?
    

----------

# 👁️ Phase 2: The AI Eye (v0.2.0)

**Goal:** Integrate Gemini Vision to make the background interactive.

### 📄 PRD (v0.2.0)

-   **Objective:** Enable "Smart Mode".
    
-   **Core Features:**
    
    -   **Smart Toggle:** A switch to enable/disable background clicking.
        
    -   **Vision API:** Clicking coordinates (x,y) sends the background image and coordinates to Gemini.
        
    -   **Identification:** System returns the name of the object (e.g., "Fox").
        
    -   **Asset Gen:** System generates a sprite based on that name.
        

### 🤖 Google AI Studio Prompt

> "Upgrade the existing app. Add a geminiService.ts file.
> 
> 1.  **Environment**: Use process.env.API_KEY for GoogleGenAI.
>     
> 2.  **Function**: identifyObjectInScene(base64Image, x, y). Use gemini-2.5-flash. Prompt it to look at the coordinates and return the single object name.
>     
> 3.  **Function**: generateAsset(prompt). Use gemini-2.5-flash-image to generate a sticker of that object.
>     
> 4.  **UI**: In App.tsx, when isSmartMode is true and user clicks Stage, show a loading spinner, call Identify -> Generate, and add the result to the Sprite list."
>     

### 🎓 Teaching Method

-   **Topic:**  **Asynchronous Functions & APIs**.
    
-   **Lesson:** How to handle async/await while keeping the UI responsive (loading states). Introduction to Multimodal AI (Text + Image input).
    

### ✅ Testing

-   Set a background image.
    
-   Turn on Smart Mode.
    
-   Click on a tree. Does the console log "Tree"? Does a Tree sprite appear?
    

----------

# ✂️ Phase 3: Transparency & Interaction (v0.3.0)

**Goal:** Improve graphical quality and add "Flashcard" behavior.

### 📄 PRD (v0.3.0)

-   **Objective:** Fix rectangular white backgrounds on sprites and create temporary learning moments.
    
-   **Core Features:**
    
    -   **Background Removal:** Client-side pixel manipulation to make white pixels transparent.
        
    -   **Flashcard Mode:** Generated sprites appear on stage with their name (Bubble text) for 5 seconds, then hide (but stay in the library).
        
    -   **Visual Feedback:** Add a targeting circle when clicking.
        

### 🤖 Google AI Studio Prompt

> "Refine the image handling in geminiService.ts and App.tsx.
> 
> 1.  **Transparency**: Create a helper removeBackground(base64) that uses an HTML Canvas to iterate through pixel data. If a pixel is white (or near white), set Alpha to 0. Apply this to all generated assets.
>     
> 2.  **Flashcard Logic**: When a smart-sprite is created:
>     
>     -   Show a speech bubble with its name.
>         
>     -   Use setTimeout to hide the sprite (visible: false) after 5000ms.
>         
> 3.  **Visuals**: In Stage.tsx, draw a pulsating circle at clickTarget coordinates."
>     

### 🎓 Teaching Method

-   **Topic:**  **Canvas API & Pixel Manipulation**.
    
-   **Lesson:** How digital images work (RGBA arrays). How to programmatically alter image data before rendering.
    

### ✅ Testing

-   Generate a "Cat". Is the background transparent or white box?
    
-   Does the Cat disappear after 5 seconds?
    

----------

# 🧩 Phase 4: Magic Disassembly (v0.4.0)

**Goal:** Use Object Detection to split a single image into multiple assets.

### 📄 PRD (v0.4.0)

-   **Objective:** "Magic All" button that decomposes the entire scene.
    
-   **Core Features:**
    
    -   **Object Detection:** API call to find bounding boxes of all objects.
        
    -   **Cropping:** Extract those boxes into separate images.
        
    -   **Library:** A modal showing all extracted parts.
        
    -   **Draggable Overlays:** Show Number Badges (#1, #2) on the stage over detected items.
        

### 🤖 Google AI Studio Prompt

> "Add a 'Magic All' feature.
> 
> 1.  **Service**: detectObjectsInScene(base64). Prompt Gemini to return JSON: { objects: [{ name, box: [ymin, xmin, ymax, xmax] }] }.
>     
> 2.  **Service**: cropImage(base64, box). Crop the original background based on these boxes.
>     
> 3.  **UI**: Add a 'Library' button. Store detected items in discoveredItems array.
>     
> 4.  **Stage**: Render discoveredItems as absolute positioned overlays with Number Badges on top of the background. Allow them to be dragged slightly."
>     

### 🎓 Teaching Method

-   **Topic:**  **JSON Schema & Coordinate Systems**.
    
-   **Lesson:** How to map normalized coordinates (0-100%) to screen pixels. Handling JSON responses from AI.
    

### ✅ Testing

-   Click "Magic All".
    
-   Do number badges appear over the Fox, Tree, and Cloud?
    
-   Does the Library show these cropped images?
    

----------

# 🎨 Phase 5: High Fidelity & Regeneration (v0.5.0) - Current Status

**Goal:** Polish the UI and fix low-quality crops using GenAI.

### 📄 PRD (v0.5.0)

-   **Objective:** Make the app look professional and ensure extracted assets are high quality.
    
-   **Core Features:**
    
    -   **UI Polish:** Premium buttons, unified toolbar, better colors.
        
    -   **Asset Regeneration:** When moving an item from "Library" -> "Sprite Bank", do not use the crop. Use AI to generate a new, whole version of that object (e.g., if a tree is cut off in the crop, generate a whole tree).
        

### 🤖 Google AI Studio Prompt

> "Refine the UX.
> 
> 1.  **Style**: Group 'Smart Click', 'Magic All', and 'Library' into a bottom-left floating toolbar with glassmorphism effects.
>     
> 2.  **Logic**: In geminiService.ts, add regenerateAssetFromImage(cropBase64, name). Prompt: 'Create a high-quality, whole vector sticker of [name] based on this reference crop'.
>     
> 3.  **Flow**: When user clicks an item in the Library, show a 'Regenerating...' overlay, call the new API, then add the result to the Stage."
>     

### 🎓 Teaching Method

-   **Topic:**  **Image-to-Image Generation**.
    
-   **Lesson:** The concept of "Reference Image" in AI generation. Why we regenerate instead of just using the crop (quality/completeness).
    

### ✅ Testing

-   Crop a "Tree" that is half cut off by the screen edge.
    
-   Add it from Library.
    
-   Does the resulting Sprite show a whole tree with a trunk?
    

----------

# 🏗️ Phase 6: Scene Reconstruction (v0.6.0) - The Next Step

**Goal:** True separation of layers by generating a clean background.

### 📄 PRD (v0.6.0)

-   **Objective:** Allow users to move objects that were originally "stuck" to the background.
    
-   **Core Features:**
    
    -   **Clean Background Gen:** AI removes identified objects to create an empty room/landscape.
        
    -   **Scene Builder:** A canvas where the user sees the Clean Background and can arrange the Regenerated Sprites before finalizing the project.
        

### 🤖 Google AI Studio Prompt

> "Implement 'Scene Reconstruction'.
> 
> 1.  **Service**: generateCleanBackground(originalBg, objectBoxes). Prompt: 'Inpaint/Remove the objects at these locations. Generate a clean, empty background scene'.
>     
> 2.  **UI**: Transform the Library Modal into a 'Scene Builder'.
>     
>     -   Background: The new Clean Background.
>         
>     -   Overlays: The Regenerated Sprites (draggable).
>         
> 3.  **Action**: Add 'Create Project' button in the Builder. This replaces the ProjectState background with the Clean one, and adds all arranged sprites to the ProjectState sprite list."
>     

### 🎓 Teaching Method

-   **Topic:**  **Inpainting & Layering**.
    
-   **Lesson:** The difference between a flat image and a layered scene. How AI "imagines" what is behind an object (Inpainting).
    

### ✅ Testing

-   Click Magic All.
    
-   Does the Scene Builder show an empty landscape (no animals)?
    
-   Are the animals floating on top?
    
-   Can I delete the tree and see the sky behind where the tree used to be?
    

----------

## 🛠 Files Required to Rebuild (Summary)

To rebuild from zero, the team needs to create these files in this order:

1.  metadata.json (Permissions)
    
2.  index.html (Tailwind, Imports)
    
3.  types.ts (Data Models - Project, Sprite, Block)
    
4.  constants.tsx (Config, Block Definitions)
    
5.  services/geminiService.ts (The AI Brain - grows with each version)
    
6.  components/BlockPalette.tsx (UI)
    
7.  components/ScriptArea.tsx (UI)
    
8.  components/Stage.tsx (The core canvas)
    
9.  components/SpriteSelector.tsx (UI)
    
10.  App.tsx (Main Logic/State Manager)
    

## 🚀 Executive Pitch (Why follow this path?)

"By following this versioned path, we de-risk the development. We validate the **UI** first (v0.1), then the **AI Feasibility** (v0.2), then **User Value** (v0.4), and finally **Commercial Polish** (v0.5/0.6). This ensures we don't build a complex AI system for a broken UI."

> Written with [StackEdit](https://stackedit.io/).
