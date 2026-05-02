# 🎨 ASEE² Concept Art → 3D Model Generation Guide

**For beginners with basic 3D knowledge using FREE tools**

---

## 🔹 RECOMMENDED WORKFLOW

**Blender + AI Add-ons → Game-Ready Models**

This is the easiest path because:
- ✅ Blender is completely free and professional-grade
- ✅ AI plugins automate the hard parts
- ✅ You can see and edit everything in real-time
- ✅ Direct export to Space Engineers format
- ✅ Large community support (lots of tutorials)

---

## 📋 WHAT YOU'LL NEED

### **Software (All Free):**
1. **Blender 4.0+** (Free, open-source 3D software)
   - Download: https://www.blender.org/download/
   - Size: ~350MB
   - System Requirements: 4GB RAM minimum (8GB+ recommended)

2. **AI Add-ons for Blender:**
   - **Zen UV** (Free tier available) - UV unwrapping
   - **DreamTexture** - AI texture generation
   - **Muster** - AI-assisted modeling

3. **Optional but helpful:**
   - **Nanobanana** (what we used for concept art) - for reference
   - **Substance Painter** (free tier) - texture painting

### **Hardware:**
- **GPU**: Helps but not required
- **RAM**: 8GB+ recommended for larger models
- **Storage**: 50GB free for tools and projects

---

## 🚀 STEP-BY-STEP SETUP (30 minutes)

### **Step 1: Install Blender (5 min)**
1. Go to https://www.blender.org/download/
2. Download Blender 4.0+ for your system
3. Install and launch
4. You'll see the splash screen - click outside it

### **Step 2: Install AI Add-ons (10 min)**
1. Go to **Edit → Preferences** (top menu)
2. Click **Add-ons** in left sidebar
3. Click **Install** button (top right)
4. Download these free add-ons:
   - **DreamTexture**: https://github.com/carson-katri/dream-textures
   - **Muster**: https://github.com/ReacherC4/Muster
5. Install each one
6. Enable them by checking the checkbox

### **Step 3: Prepare Your Concept Art (5 min)**
1. Open your concept art image in any image editor
2. Make sure it's:
   - PNG or JPG format
   - At least 512x512 pixels
   - Clear and well-lit
   - Save in a project folder

### **Step 4: Test the Setup (10 min)**
1. In Blender, create new project
2. Go to **Shading** workspace (top tabs)
3. Try DreamTexture to make sure it works
4. If it works → you're ready!

---

## 🎯 THE ACTUAL WORKFLOW (For Each Ore Block)

### **Phase 1: Image → Base 3D Model (20-30 min per model)**

**Method A: Text Prompts (Faster)**
1. Open new Blender project
2. Add empty mesh: `Shift+A → Mesh → UV Sphere`
3. Go to **Shading** workspace
4. Add **AI 3D Generator** node
5. Write prompt based on your concept art:
   ```
   "Crystalline mineral ore deposit, geometric faceted surface, 
   rough metallic texture, realistic, high detail"
   ```
6. Press Generate
7. AI creates base 3D model in ~2-5 minutes
8. Save the result

**Method B: Image-to-3D (Better quality)**
1. Use **Stable Dreamfusion** (command line tool)
2. Run: `python -m stable_dreamfusion --image concept_art.png`
3. Get high-quality 3D model
4. Import into Blender
5. Much better results but takes longer (~30-60 min)

### **Phase 2: Clean Up & Optimize (15-20 min)**

1. **Reduce polygon count:**
   - Select model → Modifiers → Add Decimation
   - Reduce ratio to 0.5 (cuts polygons in half)
   - This makes it run better in Space Engineers

2. **Remove inside faces:**
   - Select All (`A`)
   - Mesh → Clean Up → Merge by Distance
   - Remove Doubles

3. **Fix normals:**
   - Select model
   - Mesh → Shade Smooth
   - Add smooth shading for better look

### **Phase 3: Add Materials & Textures (20-30 min)**

1. Go to **Shading** workspace
2. With model selected, create new Material
3. Use **DreamTexture** to generate texture:
   - Prompt: `"Ore surface texture, metallic, realistic, 4K"`
4. Apply texture to model
5. Adjust roughness and metallic values in Material Properties

### **Phase 4: Export to Game Format (5 min)**

1. **For Space Engineers:**
   - File → Export As → FBX (.fbx)
   - Or as OBJ (.obj)
   - Settings:
     - Scale: 1.00
     - Forward: Y Forward
     - Up: Z Up

2. **Save the file:**
   - Name: `ore_name_lodX.fbx` (lod0, lod1, lod2 for different quality levels)
   - Location: Your mod's model folder

---

## 💡 TIPS FOR BEGINNERS

### **Don't Get Overwhelmed By:**
- All the buttons and menus in Blender - you'll only use 5% of them
- Making it perfect the first time - iterate!
- High polygon counts - optimizing is a step, not the whole task

### **Do Focus On:**
- **Silhouette**: Make sure the shape looks right from all angles
- **Proportions**: Check it against concept art
- **Clean topology**: Avoid intersecting faces or holes
- **Performance**: Fewer polygons = better game performance

### **Common Beginner Mistakes:**
1. ❌ Creating too much detail (use textures instead)
2. ❌ Forgetting to optimize polygon count
3. ❌ Wrong scale (Space Engineers has specific scale rules)
4. ❌ Non-manifold geometry (holes, flipped faces)

### **Fixes:**
- Use **Modifiers** (don't apply them - keep non-destructive)
- Use **Bevel** for hard edges to look realistic
- Use **Subdivision Surface** sparingly for smoothness
- Use **Normal Maps** for detail instead of geometry

---

## 📊 ESTIMATED TIME PER ORE BLOCK

| Task | Time | Notes |
|------|------|-------|
| Setup (one-time) | 30 min | Just once |
| Concept art → Base model | 20-30 min | Using AI |
| Cleanup & optimize | 15-20 min | Reduce poly count |
| Texturing | 20-30 min | Using AI textures |
| Export & test | 5-10 min | Quick check |
| **Total per model** | **60-90 min** | Get faster with practice |

---

## 🎓 LEARNING RESOURCES

**Free YouTube Channels:**
- Blender Beginner Tutorials: https://youtube.com/c/blenderumlaut
- Blender Guru (quick tips): https://youtube.com/@blenderguru
- Low Poly 3D Art: https://youtube.com/c/polyfjord

**Documentation:**
- Blender Manual: https://docs.blender.org/
- DreamTextures Docs: https://github.com/carson-katri/dream-textures

**Community:**
- r/blender (Reddit) - super helpful
- Blender Stack Exchange - Q&A forum
- Blender Discord - real-time help

---

## ⚙️ ALTERNATIVE: Stable Dreamfusion (Command Line)

**If you want higher quality AI generation:**

### **Installation (30 min):**
```bash
# Install dependencies
pip install torch torchvision torchaudio pytorch3d

# Clone Stable Dreamfusion
git clone https://github.com/ashawkey/stable-dreamfusion.git
cd stable-dreamfusion

# Install Stable Dreamfusion
pip install -r requirements.txt
```

### **Usage (60-90 min per model):**
```bash
python main.py --image concept_art.png --workspace output/model_name
```

### **Pros:**
- Higher quality output
- Better for complex shapes
- More control over generation

### **Cons:**
- Command line (less beginner-friendly)
- Slower (60-90 min per model)
- Requires GPU (NVIDIA recommended)
- More setup required

---

## 🎬 QUICK START CHECKLIST

- [ ] Download and install Blender
- [ ] Install DreamTexture and Muster add-ons
- [ ] Enable add-ons in preferences
- [ ] Create test project with simple sphere
- [ ] Generate test texture with AI
- [ ] Export test model as FBX
- [ ] Review concept art and plan first ore block
- [ ] Generate first 3D model
- [ ] Optimize and export
- [ ] Test in Space Engineers

---

## ❓ TROUBLESHOOTING

### **"Add-ons not showing up"**
- Restart Blender after installing
- Check Preferences → Add-ons → search by name
- Make sure checkbox is enabled

### **"AI generation is too slow"**
- Use text prompts instead of image-to-3D
- Reduce resolution of concept art
- Close other apps to free up RAM

### **"Model looks terrible"**
- AI is probabilistic - try again with better prompts
- Adjust settings and generate multiple versions
- Pick the best one and edit in Blender

### **"Can't export as FBX"**
- Make sure all modifiers are applied (Ctrl+A → Apply All)
- Check for non-manifold geometry (Mesh → Clean Up)
- Try exporting as OBJ instead

---

## 🎯 NEXT STEPS

1. **Set up Blender** (30 min)
2. **Watch one beginner tutorial** (15 min)
3. **Generate your first ore block model** (60-90 min)
4. **Share it with the mod team for feedback**
5. **Iterate and improve**

You'll get faster with each model! 🚀

