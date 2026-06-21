# Skill Graph Clustering & Learner Segmentation using Unsupervised Learning

# Executive Summary

This project focuses on analyzing student skill profiles, identifying skill gaps, segmenting learners based on proficiency levels, discovering skill relationships, and predicting future skill proficiency using machine learning techniques. The solution provides personalized learning recommendations to support skill development and improve learning outcomes.

# Dataset Overview

Dataset Size: 1200 Records

Student Count: 150+

Skills Covered: 22+

Features:

- Student_ID
- Skill_Name
- Skill_Score
- Assessment_Score
- Course_Completion_Percentage
- Learning_Hours
- Assignment_Completion_Rate
- Login_Frequency
- Skill_Category
- Proficiency_Level

# Data Preprocessing

The following preprocessing steps were performed:

- Missing Value Handling
- Duplicate Removal
- Feature Encoding
- Feature Scaling
- Outlier Detection
- Exploratory Data Analysis

# Skill Gap Analysis

The analysis identified:

- Strong skill areas with high proficiency scores
- Weak skill areas requiring improvement
- Learning gaps across different skill categories
- Student engagement patterns affecting skill development

# Cluster Analysis

K-Means Clustering was used to segment students into:

- Beginner Learners
- Intermediate Learners
- Advanced Learners

The clustering process helped identify groups of students with similar learning behavior and skill profiles.

Silhouette Score was used to evaluate clustering quality.

# Association Rule Mining

Association Rule Mining was performed using the Apriori Algorithm.

The analysis identified:

- Frequently learned skills
- Related skill categories
- Learning dependencies
- Skill combinations commonly observed among learners

# Future Skill Prediction

A Random Forest Regressor was developed to predict future skill proficiency.

Evaluation Metrics:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score
- Cross Validation Score

# Recommendation Strategy

Recommendations were generated based on:

- Learner clusters
- Skill proficiency levels
- Learning patterns
- Association rules
- Predicted future skill scores

# Visualizations

Generated visualizations include:

- Skill Distribution Analysis
- Skill Gap Heatmap
- Cluster Visualization
- Skill Correlation Matrix
- Learning Path Recommendation Dashboard
- Future Skill Prediction Graph
- Feature Importance Chart

# Key Findings

- Students can be effectively segmented based on skill profiles.
- Multiple skills exhibit strong learning relationships.
- Learning hours and assessment scores significantly influence skill proficiency.
- Predictive models can estimate future skill performance with reasonable accuracy.

# Business Recommendations

- Provide personalized learning paths for each learner group.
- Prioritize weak skill areas identified through skill gap analysis.
- Recommend frequently associated skills together.
- Increase learning engagement for beginner learners.
- Use predictive insights to improve skill development outcomes.

# Conclusion

Conclusion

This project successfully implemented K-Means Clustering for learner segmentation, Association Rule Mining for skill relationship discovery, and Random Forest Regression for future skill proficiency prediction. The generated insights can be used to identify skill gaps, recommend personalized learning paths, and improve learning outcomes.