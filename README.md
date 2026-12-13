# App Review Classifier

## Question
Can a model sort WhatsApp reviews into bug, feature, complaint and praise?

## Data
500 recent English-store reviews (India) from Google Play.
Labelled with AI help. 16 unclear reviews were left out, leaving 484.

## Method
TF-IDF with logistic regression, tested with 5-fold cross-validation.

## Results
| Model | Accuracy | Macro F1 |
|---|---|---|
| Always "praise" | 0.79 | 0.22 |
| Word TF-IDF | 0.82 | 0.55 |
| Character TF-IDF | 0.83 | 0.54 |

## Limitations
- Most reviews are praise.
- Only 14 feature requests.
- Some reviews are not in English.
- Labels may contain mistakes.

## Next steps
Collect more bug and feature reviews, and compare with an LLM.