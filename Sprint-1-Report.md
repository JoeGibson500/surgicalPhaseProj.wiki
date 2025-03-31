# Sprint 1 - Project setup & Dataset Verification

### Duration : 28th Feb - 4th March ( 5 days ) 


## Sprint Goals & Objectives: 

The purpose of this sprint was to establish a structured data preprocessing pipeline for surgical phase recognition, ensuring dataset consistency, extracting relevant metadata, and preparing the data for feature extraction and model training. This included: 


| **Requirement**            | **Description** | **Completed** |
|----------------------------|----------------|--------------|
| **File Management**         | Standardize and rename files to ensure a uniform dataset structure. | Yes |
| **Data Preprocessing Setup** | Implement scripts to handle dataset structuring and organization. | Yes |
| **Consistency Checks**      | Ensure dataset integrity by verifying missing files, phase labels, and timestamp accuracy. | Yes |
| **Metadata Extraction**     | Extract key metadata (e.g., video name, duration, resolution, FPS, phase transitions) for structured analysis. | Yes |
| **Data Visualization**      | Generate visual insights into video durations, phase distributions, and transition probabilities. | Yes |
| **Frame Extraction**       | Extract frames from video data to feed into model for next sprint.  | No | 


##  Methodology: 
### Data processing scripts implemented:
- **rename_files.py** → Standardizes file names by removing unnecessary prefixes​
- **extract_metadata.py** → Extracts video metadata and saves it as CSV​
- **check_consistency.py** → Ensures missing files and phase labels are correctly formatted​
- **analyse_data.py** → Visualizes phase distributions, transitions, and video durations

## Results: 
- Videos were successfully renamed to a consistent standard, removing leading **"Task_"** strings from video names to avoid confusion 
- Video metadata was extracted and important information including Video Name, Duration (s), Resolution, FPS, Frame Count, Number of Phases, and Total Phase Transitions was stored in **reports/video_metadata.csv**. 
- Consistency checks were performed, concluding that all videos had a matching timestamp file and vice versa. All timestamp files contained consistent column formatting. The phase labels extracted were as expected. 
- Video and phase data was successfully extracted and visualised in preparation for analysis. The results recorded are as follows: 

### Video Durations: 

![video_durations_boxplot_labeled](https://github.com/user-attachments/assets/9568c140-1e34-4434-98ea-a994891c853d)

### Video results analysis:

- Dataset Size & Coverage:
The dataset consists of 86 videos, covering a diverse range of surgical procedures.
This ensures a **broad representation** of different surgical phases, though additional balancing may be necessary.
- Duration Distribution & Variability:
The minimum video duration is **25.96 seconds**, while the maximum duration reaches **797.23 seconds** (≈13 minutes).
The wide range suggests significant **variability** in procedure lengths, which may require normalization or sequence length adjustments when training the model.
- Presence of outliers:
The long tail in the box plot suggests the presence of **outlier** videos with significantly longer durations.
These may represent extended surgical procedures or recordings that need segmentation into phases to improve model training.
The variation in video lengths may need to be addressed when preparing input sequences for model training.

- Potential considerations:
If necessary, could include padding shorter videos or applying windowed sampling for longer recordings.

### Average phase lengths & frequencies:

![phase_lengths](https://github.com/user-attachments/assets/1ff9531a-d60e-4c1e-a50c-013cc248b478)

![phase_frequency_graphs](https://github.com/user-attachments/assets/ecbdafb8-52c8-4001-a74d-5110b6e0acc3)

### Phase lengths & frequencies results analysis:

- Common phase length: 
The average phase length is 12.18 seconds, as indicated by the red dashed line.
Most phases have durations around or slightly above the average, with the exception of some phases that are significantly shorter or longer.
Some phases may be naturally shorter or longer due to their complexity or required actions.
Variational frequency of phases:
The most common phase, "uva-pick up", occurs over 200 times in the dataset. 
Several phases appear far less than others, suggesting a class imbalance in the dataset. 

- Potential considerations: 
Phase lengths should not impact model training / performance -- all phases seem to be around the same length. 
The less frequent phases may impact this however. If imbalance becomes a significant issue, we may have to considerd data augmentation techniques or class balancing strategies  


### Phase transitions:

![phase_transition_heatmap](https://github.com/user-attachments/assets/f29b4bb4-03ac-468a-98e5-76d2fea724b9)

### Phase transition analysis: 

- Strong self-transition tendencies: 
Many phases have high probabilities of transitioning to themselves.
This suggests that some phases are relatively long and stable, meaning they tend to last longer before transitioning to another phase. 
- Rare or Unlikely Transitions:
Some transitions are very unlikely (near 0), meaning those phases very rarely follow each other directly.
For example:
"uva pull through" almost never transitions to other phases except itself or "uva pick-up".

- Potential considerations: 
The structured phase sequences make it easier for a Temporal Convolutional Network to learn meaningful patterns.
Some transitions happen very rarely, which could cause class imbalance issues during training.
Again, possible solutions could include data augmentation. 


### Challenges & Blockers  
**Issue: Inconsistent Naming of Videos**  
- Some videos had inconsistent naming conventions, making them difficult to process.  
**Resolution:** Implemented a **renaming script** (`rename_files.py`) to standardize file names.  

**Issue: Phase Labels Contained "(partial)" or "(attempted)"**  
- Some phase names contained extra descriptors that were unnecessary.  
**Resolution:** Created the helper function `clean_phase_name()` to remove these labels for simplicity.  

**Issue: Frame Extraction Not Yet Completed**  
- Extracting frames now **may introduce bias** due to variable video lengths.  
**Next Steps:** Research and implement **balanced sampling strategies** in Sprint 2.


## Next Steps & Sprint 2 Plan  

### **Planned Objectives for Sprint 2**  
The next sprint will focus on feature extraction and preparing input data for model training, ensuring that the dataset is structured correctly for a Temporal Convolutional Network (TCN). The key objectives include:  

| **Requirement**            | **Description** | **Planned Completion** |
|----------------------------|----------------|----------------|
| **Frame Extraction**       | Implement frame extraction strategies to create model-ready input sequences. | Sprint 2 |
| **Feature Extraction**     | Extract spatial features from surgical video frames using pre-trained CNNs (e.g., ResNet). | Sprint 2 |
| **Motion-Based Features**  | Investigate and implement optical flow or frame-difference techniques to capture temporal motion. | Sprint 2 |
| **Data Formatting**        | Structure extracted features into a sequence format suitable for a TCN. | Sprint 2 |
| **Baseline Model Setup**   | Implement a basic TCN model and test training on sample sequences. | Sprint 2 |

---

### **Adjustments Based on Sprint 1 Findings**  
During Sprint 1, some key observations and challenges arose that will influence the next steps:  

- **Frame Extraction Strategy Needs Refinement**  
  - The variation in video lengths raises the question of how to extract frames from longer videos without introducing bias.  
  - A uniform sampling approach, phase-aware extraction, or adaptive frame selection will be explored.  

- **Ensuring Phase Balance in Training Data**  
  - The phase length and frequency analysis suggests potential class imbalance that could impact model training.  
  - Solutions such as balanced sampling or data augmentation for underrepresented phases may be required.  

- **Feature Extraction Methods Need Comparison**  
  - While CNN-based spatial feature extraction is planned, additional methods such as **temporal embeddings (optical flow, frame deltas)** will be tested.  
  - Comparisons will be made to determine which features provide the best accuracy for surgical phase recognition.  

---

### **Key Deliverables for Sprint 2**  
By the end of Sprint 2, the goal is to have:  
- A working frame extraction pipeline with balanced sampling.  
- Extracted CNN features and motion-based features from surgical videos.  
- A structured dataset prepared for TCN input.  
- A baseline TCN model implemented and tested on sample sequences.  


 




