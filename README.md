# DermAI Diagnostics Skin Cancer Risk Analysis
## Analyzing skin lesions to uncover diagnostic patterns, risk factors, and early detection opportunities using advanced SQL

![image alt](https://github.com/yvonnemetet-netizen/My-Image-folder-/blob/main/sunscreen.jpg)
*Disclaimer:The dataset used in this project is synthetic and was generated solely for research, learning, and demonstration purposes. 
It does not contain any real patient information and should not be interpreted as representing actual clinical data or outcomes.*

## Business Introduction
Skin cancer remains one of the most prevalent and deadly diseases worldwide, yet timely detection significantly improves survival outcomes. At DermAI Diagnostics, 
we leverage machine learning and clinical dermatology research to enhance early diagnosis and treatment. This project analyzes a comprehensive dermatology dataset 
to identify patterns in skin cancer diagnosis, environmental risk factors, and patient demographics. Using SQL as the primary analytical tool, 
we uncover actionable insights to improve early detection rates and guide targeted public health interventions.  

## Methodology
1. Imported a comprehensive skin cancer dataset containing patient demographics and lesion details.
2. Joined tables using the common field patient_id to create a unified patient profile.
3. Executed structured SQL queries to identify trends and patterns within the dataset.
4. Derived data-driven insights to inform prevention, early detection, and targeted awareness strategies.

## Dataset Overview
- Source: DermAI Diagnostics Clinical Database
- Records: 1,088 skin lesions from unique patients
- Tables: 2 (table1: patient demographics, table2: lesion characteristics)

## Data
![image alt](https://github.com/yvonnemetet-netizen/My-Image-folder-/blob/main/Skin_table_schema%20.png)
The Entity Relationship Diagram (ERD) illustrates the logical relationships between the two tables — patient information and lesion information ensuring data integrity 
and efficient query execution. Each patient record is uniquely identified by a patient_id, which serves as the primary key linking to corresponding lesion data. 
This relational model enables seamless integration of demographic, clinical, and environmental variables, facilitating comprehensive analyses. 

## Technical Skills Demonstrated
## SQL Proficiency
 1. Multi-table JOINs - Combining patient demographics with lesion data
 2. Window Functions - PARTITION BY for within-group calculations
 3. Conditional Logic - CASE WHEN for categorization and flagging
 4. Aggregate Functions - COUNT, AVG, SUM, MIN, MAX with GROUP BY
 5. Filtering - WHERE and HAVING clauses for data refinement
 6. Feature Engineering - Creating derived variables from raw data

## Diagnostic Categories:
- BCC = Basal Cell Carcinoma (most common skin cancer)
- SCC = Squamous Cell Carcinoma (second most common)
- MEL = Melanoma (deadliest form)
- ACK = Actinic Keratosis (precancerous)
- NEV = Nevus/mole (benign)
- SEK = Seborrheic Keratosis (benign)
- SEK = Seborrheic Keratosis (benign)

## Key SQL Queries
## Query 1: Skin Cancer History
![image alt](https://github.com/yvonnemetet-netizen/My-Image-folder-/blob/main/skin_cancer_history.png)

Analysis of recurrence rates revealed distinct patterns across cancer types. BCC had the highest recurrence at 46.89%, followed by SCC at 41.07% and MEL at 35.29%. 
ACK, being a precancerous lesion, showed a much lower recurrence rate of 11.71%. These findings suggest that malignant skin cancers, particularly BCC and SCC, 
have a strong tendency to recur in patients with a prior history of skin cancer, emphasizing the need for ongoing monitoring and follow-up care.

## Query 2: Diagnostic Symptom Profile
![image alt](https://github.com/yvonnemetet-netizen/My-Image-folder-/blob/main/Diagnostic_Symptom.png)
![image alt](https://github.com/yvonnemetet-netizen/My-Image-folder-/blob/main/Diagnostic_Symptom2.png)

This query examined symptom clustering by cancer type. BCC had the highest bleeding rate at 59.7%, consistent with its aggressive, ulcerative nature. 
MEL, despite being malignant, showed 0% bleeding, confirming that bleeding is not a reliable indicator for melanoma detection.

## Query 3: Age and Gender Disparity
![image alt](https://github.com/yvonnemetet-netizen/My-Image-folder-/blob/main/Age_gender_disparity.png)

This analysis explored demographic patterns across cancer types. Women developed MEL on average 17 years earlier than men, suggesting the need for gender-specific screening strategies. 
Only MEL and NEV showed notable gender–age differences, implying potential biological or behavioral influences.

## Query 4: Environmental Risk Factors
![image alt](https://github.com/yvonnemetet-netizen/My-Image-folder-/blob/main/environmental_factors.png)

This query assessed how infrastructure and occupation influence cancer distribution. Over 74% of ACK cases occurred among individuals without piped water or sewage systems, 
linking poor infrastructure to outdoor labor and chronic sun exposure. BCC showed a mixed socioeconomic profile, affecting both agricultural workers and residents of affluent 
areas, indicating that risk spans all social groups. SCC and MEL were more frequently detected in regions with better infrastructure, suggesting improved healthcare access and 
earlier detection rather than higher incidence. Pesticide exposure also emerged as an independent risk factor, compounding UV-related damage and elevating cancer risk among agricultural workers.

## Query 5: Anatomical Cancer Distribution
![image alt](https://github.com/yvonnemetet-netizen/My-Image-folder-/blob/main/Anatomical_Cancer_Distribution.png)

This analysis revealed strong anatomical patterns in skin cancer occurrence. Chronic sun-exposed regions such as the forearm and hand had the highest ACK rates (over 85%), 
reflecting occupational UV damage. BCC was concentrated in high-exposure areas such as the nose, back, and neck. The lips emerged as a critical risk site, with more than 85% 
of lesions being precancerous or malignant. MEL appeared more often on intermittently exposed regions like the back and thigh, indicating risks associated with occasional 
intense sun exposure.

## Query 6: Biopsy Confirmation Analysis
![image alt](https://github.com/yvonnemetet-netizen/My-Image-folder-/blob/main/Biopsy%20Patterns%20.png)

Results demonstrated exceptional diagnostic precision among clinicians. Every malignant case (BCC, SCC, and MEL) was correctly identified and biopsied, while very few 
benign lesions underwent biopsy—showing a low false-positive rate. This highlights strong clinical judgment and effective symptom-based triage. Although only 20.61% of 
ACK cases were biopsied, those selected showed higher rates of concerning features—15% presented bleeding compared to 7% of non-biopsied cases. This pattern indicates 
that clinicians prioritized biopsies for lesions exhibiting clear malignant potential. 

## Recommendations
- Strengthen diagnostic vigilance with continued clinician training and AI-assisted skin cancer detection.
- Prioritize nose/face/hand examinations (highest cancer concentrations)
- Start melanoma screening for women at age 40 (not 50)
- Enhance recurrence monitoring through regular follow-ups and recurrence tracking.
- Deploy mobile clinics to areas without piped water/sewage (75% of ACK)
- Create sun protection programs for outdoor workers (hand/forearm hotspots)
- Develop gender-specific screening guidelines (17-year melanoma age gap)
- Integrate predictive analytics to anticipate recurrence and optimize patient management strategies.

## Thankyou


    
   
