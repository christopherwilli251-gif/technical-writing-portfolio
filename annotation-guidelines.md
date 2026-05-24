# Product Image Annotation Guidelines

> **Version:** 1.0  
> **Last Updated:** May 24, 2026  
> **Author:** Christopher Williams  
> **Platform:** Labelbox  
> **Project:** Retail Product Recognition Dataset

---

## 1. Project Overview

### 1.1 Purpose
These guidelines establish standardized procedures for annotating retail product images to train computer vision models for automated product recognition in e-commerce applications.

### 1.2 Scope
- **Dataset Size:** 50,000+ product images (target)
- **Categories:** Electronics, Clothing, Food & Beverage, Home & Garden, Sports
- **Annotation Type:** 2D Bounding Boxes
- **Quality Target:** 97%+ annotation accuracy

### 1.3 Stakeholders
- **Annotators:** Primary labeling team
- **Reviewers:** Senior annotators performing QC
- **ML Engineers:** Model training and validation team
- **Project Managers:** Timeline and quality oversight

---

## 2. Annotation Standards

### 2.1 Bounding Box Requirements

#### 2.1.1 Tightness
- **Rule:** Bounding box must touch the outermost pixels of the object
- **Tolerance:** No more than 5 pixels of background on any side
- **Exception:** For reflective surfaces (glass, metal), allow 2-pixel buffer to avoid cutting off highlights

#### 2.1.2 Completeness
- **Rule:** Entire visible object must be enclosed
- **Partial Occlusion:** If object is >50% visible, annotate full extent; if <50% visible, mark as "occluded" and annotate visible portion
- **Truncation:** If object extends beyond image boundary, annotate to the edge and mark as "truncated"

#### 2.1.3 Single Object per Box
- **Rule:** One bounding box per distinct product
- **Exception:** For product bundles (e.g., "drill set" with multiple pieces), use one box enclosing all components
- **Prohibited:** Do not create overlapping boxes for the same object

### 2.2 Category Classification

| Category | ID | Examples | Complexity | Notes |
|----------|-----|----------|------------|-------|
| Electronics | 1 | Phones, laptops, headphones | Medium | Watch for cables and accessories |
| Clothing | 2 | Shirts, pants, shoes | High | Fabric folds create irregular shapes |
| Food & Beverage | 3 | Snacks, drinks, cans | Low | Standard packaging shapes |
| Home & Garden | 4 | Furniture, tools, plants | Medium | Varying sizes and orientations |
| Sports | 5 | Balls, rackets, gear | Medium | Often photographed in action poses |

### 2.3 Quality Thresholds

```
Minimum Requirements:
├── Annotation Confidence: ≥ 0.85
├── Image Quality Score: ≥ 0.70
├── Bounding Box IoU (vs. gold standard): ≥ 0.90
└── Annotation Time: 30-120 seconds per object
```

---

## 3. Step-by-Step Annotation Workflow

### Step 1: Image Review (5-10 seconds)
1. Examine full image for product placement
2. Identify all products requiring annotation
3. Note lighting conditions and background complexity
4. Flag images with quality issues (blur, overexposure)

### Step 2: Category Selection (5 seconds)
1. Refer to Category Classification table (Section 2.2)
2. Select most specific subcategory when available
3. When uncertain between two categories:
   - Choose primary function over material
   - Example: "Smartwatch" → Electronics (not Clothing)

### Step 3: Bounding Box Drawing (30-90 seconds)
1. Click and drag to create initial box
2. Adjust corners to touch outermost pixels
3. Verify tightness using zoom (2x magnification)
4. Check all four sides against guidelines

### Step 4: Quality Self-Check (10 seconds)
1. Toggle box visibility on/off to verify accuracy
2. Compare against examples in reference gallery
3. Confirm category label matches visual characteristics
4. Submit if confident; flag for review if uncertain

---

## 4. Common Errors & Troubleshooting

### 4.1 Frequent Mistakes

| Error Type | Example | Correction |
|------------|---------|------------|
| Loose Box | 20px gap around object | Tighten to 5px maximum |
| Cut-off Object | Missing product corner | Extend box to include full object |
| Wrong Category | Labeling "sports watch" as Clothing | Reclassify as Electronics |
| Missing Object | Not annotating small accessory | Add separate box for each distinct item |
| Duplicate Box | Two boxes for same product | Delete duplicate, keep most accurate |

### 4.2 Edge Cases

**Case 1: Multiple Products in One Image**
- Annotate each product individually
- Maintain consistent box size relative to object scale
- Do not group unrelated products

**Case 2: Product with Packaging**
- Annotate outer packaging boundary (not individual items inside)
- Exception: If packaging is transparent and contents are primary focus, annotate contents

**Case 3: Reflective/Mirrored Surfaces**
- Include reflection if it provides object information
- Exclude pure glare spots that obscure object detail

**Case 4: Textured/Patterned Backgrounds**
- Ensure box edges clearly distinguish object from background
- When ambiguous, prefer slightly larger box over cutting off object

---

## 5. Quality Assurance Process

### 5.1 Review Cycle
```
Annotator Submission → Automated QC Check → Senior Reviewer → Feedback Loop → Final Approval
```

### 5.2 Review Criteria
- **Pass:** All guidelines met, confidence ≥ 0.95
- **Minor Revision:** 1-2 small adjustments needed (confidence 0.85-0.94)
- **Major Revision:** Significant errors requiring re-annotation (confidence < 0.85)
- **Reject:** Unsalvageable annotation (image quality issue or fundamental misunderstanding)

### 5.3 Inter-Annotator Agreement (IAA)
- **Target:** Cohen's Kappa ≥ 0.85
- **Method:** 10% random sample annotated by 2+ annotators
- **Resolution:** Senior reviewer adjudicates disagreements
- **Retraining:** Annotators with Kappa < 0.80 receive targeted coaching

---

## 6. Tools & Platform Configuration

### 6.1 Labelbox Setup
- **Project:** Retail Product Recognition
- **Ontology:** 5 main categories, 15 subcategories
- **Annotation Type:** Bounding Box (Rectangle)
- **Required Fields:** Category, Confidence Score, Review Status
- **Optional Fields:** Occlusion Flag, Truncation Flag, Notes

### 6.2 Keyboard Shortcuts
| Shortcut | Action |
|----------|--------|
| `R` | Create new bounding box |
| `Delete` | Remove selected box |
| `Tab` | Toggle between boxes |
| `Ctrl + Z` | Undo last action |
| `Ctrl + +` | Zoom in |
| `Ctrl + -` | Zoom out |

### 6.3 Export Formats
- **Primary:** COCO JSON (xyxy format)
- **Secondary:** YOLO (normalized xywh)
- **Backup:** Pascal VOC XML
- **Metadata:** Included in annotations (image quality, lighting, background)

---

## 7. Performance Metrics

### 7.1 Annotator KPIs
| Metric | Target | Measurement |
|--------|--------|-------------|
| Daily Throughput | 150-200 images | Platform analytics |
| Accuracy Rate | ≥ 97% | QC review results |
| Average Time/Image | 45-90 seconds | Platform timer |
| Review Pass Rate | ≥ 95% | First-pass approval |

### 7.2 Dataset Quality Metrics
| Metric | Target | Current |
|--------|--------|---------|
| Total Annotations | 50,000 | 12,500 |
| Confidence ≥ 0.90 | 95% | 93% |
| IoU ≥ 0.90 | 92% | 89% |
| Missing Annotations | < 1% | 0.8% |

---

## 8. Version History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 0.1 | 2026-04-15 | Initial draft | C. Williams |
| 0.2 | 2026-04-22 | Added edge cases section | C. Williams |
| 0.3 | 2026-05-01 | Updated category definitions | Review Team |
| 1.0 | 2026-05-24 | Final release for production | C. Williams |

---

## 9. Contact & Support

**Technical Questions:** annotation-support@techsolutions.com  
**Quality Issues:** qc-team@techsolutions.com  
**Platform Issues:** labelbox-support@labelbox.com  
**Emergency Escalation:** project-manager@techsolutions.com

**Documentation Maintained By:** Christopher Williams, Senior Technical Writer & Data Analyst

---

*© 2026 Tech Solutions Inc. Internal Use Only. Do not distribute.*
