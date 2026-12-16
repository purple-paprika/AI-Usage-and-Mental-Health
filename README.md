# AI usage in higher-education and wellbeing
EDA of a statistical structure showcasing how to describe behavioural relationship with AI usage. 
This project uses Python and Jupyter Notebook to explore realistic behavioural and psychological patterns observed in modern higher-education environments.

## Overview
The use of Artificial Intelligence in the academic world has sparked a debate between academics, parents and students. On the one hand, we are witnessing the rise of a generation of tech savvy, proactive young adults that can blend AI tools in their workflow to prepare assignments and do further research. On the other hand, long exposure to screen time and relying on a lack of initiative to solve problems with their own skills, could increase anxiety levels and be linked to burnout. However, there are other factors to consider such as anxiety about career uncertainty, burn out and pressure due to other actors.

This synthetic data set contains 15,000 student records engineered to simulate realistic behavioural and psychological patterns observed in modern higher-education environments. Subjects used generative AI tools such as ChatGPT, Claude, Gemini, and Copilot to learn, complete assignments, prepare for placements, and develop professional skills.
The aim of this analysis was to simulate EDA of a statistical structure and showcasing how to describe behavioural relationships.

### What this project covers
- Loading and cleaning of student records data
- Handling of missing values in numeric columns
- Identification of target variables distribution
- A full PDF report of the analysis available in the `Docs` folder
- Detailed documentation of the full analysis approach and methodology


## Dataset Information

**File:** `ai_dependency_career_anxiety_students.csv`

| Columns              
|------------------------------------------|
| student_id                           
| age                                  
| gender                                
| degree_type                          
| stream                                
| year_of_study                         
| college_tier                          
| urban_or_rural                        
| daily_ai_tool_usage_hrs               
| primary_ai_tools_used             
| uses_ai_for_assignments               
| ai_replaces_own_thinking_score        
| ai_dependency_score                  
| placement_anxiety_score              
| fear_of_job_loss_to_ai               
| career_clarity_score                  
| internship_experience                
| weekly_job_application_count         
| resume_confidence_score              
| interview_anxiety_score              
| daily_study_hours                     
| self_learning_hours_per_week        
| skill_development_courses_taken       
| social_media_hrs_per_day            
| sleep_hours                        
| stress_level                          
| burnout_score                        
| motivation_score                      
| seeks_career_counseling            
| overall_career_readiness_score        

The dataset This dataset explores the intersection of:
- AI adoption behavior
- academic productivity
- placement anxiety
- mental health indicators
- professional preparedness

## Key Findings from the Analysis
Based on the strongest correlations, we can infere that: People who spend more time using AI tools and who feel AI replaces more of their own thinking tend to report higher AI dependency.
Daily AI tool usage (hours): 0.716
AI replaces own thinking score: 0.658

People who report greater stress also tend to report greater fear of losing their jobs to AI.
Fear of job loss to AI (0.405) It raises an interesting question about whether technological uncertainty contributes to employment-related stress.

Stress has very weak correlations with AI dependency and daily AI usage. This suggests that people who use AI more frequently do not necessarily report higher stress. The fear of AI replacing jobs (0.405) is more closely associated with stress than actual AI usage (0.093).

### Implications
The results consistently showed  a potential connection between reliance on AI tools and individuals' perceptions of their own cognitive independence. Moderate positive correlations were also observed with fear of job displacement and burnout, suggesting that workplace-related concerns may be associated with increased AI dependency.
In contrast, social media usage and general stress levels showed very weak relationships.
In conclusion, AI dependency appears more closely associated with AI-specific behaviours and perceptions than with general digital habits or stress-related factors. Further analysis would be needed to investigate whether these relationships are statistically significant and whether other variables influence these patterns.

## Technologies Used

- **Python**
- **Pandas** – data loading and manipulation
- **NumPy** – numerical operations
- **Matplotlib & Seaborn** – data visualization
- **SciPy** – statistical tests (t-test)
- **Scikit-learn** – linear regression
- **Statsmodels** – time-series seasonal decomposition
- **Jupyter Notebook** – interactive analysis and documentation
---
