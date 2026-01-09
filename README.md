# SME-Navigator: EU AI Act Compliance for Finnish Businesses

Final project for the Building AI course project.

## Summary

SME-Navigator is an AI-driven tool designed to help Finnish small and medium enterprises (SMEs) determine their risk level under the **EU AI Act**. It uses a classification model to categorize AI systems as "Unacceptable," "High," or "Limited/Minimal" risk and provides a localized roadmap for compliance in the Finnish business context.

## Background

Which problems does your idea solve? How common or frequent is this problem? What is your personal motivation? Why is this topic important or interesting?

* **Regulation Complexity**: Many Finnish SMEs lack the legal resources to interpret the complex EU AI Act, leading to "innovation paralysis".
* **High Stakes**: Non-compliance can lead to heavy fines, while early compliance is a competitive advantage.
* **Frequency**: There are thousands of SMEs in Finland currently integrating AI that will be affected by this legislation in the coming years.
* **Motivation**: I want to ensure that Finnish innovation isn't slowed down by bureaucracy and that small businesses have the same access to regulatory clarity as large corporations.

## How is it used?

The solution is a web-based questionnaire where an SME representative answers specific questions about their AI product’s use case (e.g., "Is it used for employee recruitment?" or "Does it use biometric data?"). 

The user receives an immediate risk classification probability and a checklist of required actions, such as technical documentation or human oversight requirements.

![AI Risk Pyramid](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d4/EU_AI_Act_Risk_Categories.png/800px-EU_AI_Act_Risk_Categories.png)

## Data sources and AI methods

The project uses the following data and techniques:
* **Data Sources**: Official legal texts of the **EU AI Act** (Annex III) and guidelines from the **Finnish Transport and Communications Agency (Traficom)**.
* **AI Method**: **Logistic Regression** is used to classify the risk level. Because Logistic Regression is highly interpretable, the tool can explain *which* factor (e.g., "Biometric Use") most influenced the high-risk score.

Example of the internal classification logic:
```python
import numpy as np
from sklearn.linear_model import LogisticRegression

# Features: [Critical Infrastructure, Biometrics, Education, Recruitment]
X_train = np.array([[1, 0, 0, 1], [0, 0, 0, 0], [0, 1, 1, 0]])
y_train = np.array([1, 0, 1]) # 1 = High Risk

model = LogisticRegression()
model.fit(X_train, y_train)
