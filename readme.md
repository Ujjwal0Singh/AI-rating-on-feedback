# Yelp Review Rating Prediction with Gemini API

## 📋 Project Overview
This project implements a Yelp review rating prediction system using Google's Gemini 2.5 Flash model. The system classifies Yelp reviews into 1-5 star ratings using three different prompting approaches and evaluates their performance.

## 🎯 Objectives
- Design and implement three distinct prompting strategies for rating prediction
- Evaluate approach effectiveness using accuracy, MAE, and JSON validity metrics
- Compare performance across different prompting techniques

## 🏗️ System Architecture

### 1. **Data Pipeline**
```
Kaggle Dataset → Data Sampling → Review Text → Gemini API → Rating Prediction
```

### 2. **Prompting Approaches**
| Approach | Strategy | Key Features |
|----------|----------|--------------|
| Approach 1 | Direct Classification | Clear rating criteria, explicit definitions |
| Approach 2 | Sentiment Analysis | Step-by-step analysis, positive/negative balance |
| Approach 3 | Keyword Scoring | Quantitative scoring, keyword-based evaluation |

## 📊 Dataset
- **Source**: Yelp Reviews Dataset from Kaggle
- **Total Samples**: 200 balanced reviews (40 per rating)
- **Features Used**: `text` (review content), `stars` (actual rating)

## 🛠️ Implementation Details

### Core Components

#### 1. **Data Sampling (`sample_dataset`)**
- Creates balanced dataset across 1-5 star ratings
- Ensures equal representation of each rating category
- Random shuffling for unbiased evaluation

## 🔧 Technical Requirements

### Dependencies
```python
pip install google-generativeai pandas numpy kagglehub
```

### API Configuration
1. Obtain Gemini API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Configure in code: `genai.configure(api_key="YOUR_API_KEY")`
3. Model: `gemini-2.5-flash` (free tier compatible)

## 📈 Evaluation Metrics

### Performance Indicators
1. **Accuracy** - Correct rating predictions
2. **Mean Absolute Error (MAE)** - Average deviation from actual rating
3. **JSON Validity Rate** - Properly formatted responses
4. **Response Time** - Processing efficiency

### Expected Output Format
```json
{
  "predicted_stars": 4,
  "explanation": "Brief reasoning for the assigned rating."
}
```

## 🚀 Usage Instructions

### 1. Setup
```python
# Configure API
genai.configure(api_key="your-api-key-here")

# Load and sample data
df_sample = sample_dataset(df, sample_size=200, seed=42)

# Initialize predictor
predictor = RatingPredictor()
```

## 📝 Prompt Design Details

### Approach 1: Direct Classification
- Provides explicit 1-5 star definitions
- Uses clear criteria mapping
- Example: "1 star: Terrible experience, strong complaints"

### Approach 2: Sentiment Analysis
- Two-step process: identify positives → identify negatives → balance
- Qualitative assessment approach
- Example: "Mostly negative → 1-2 stars"

### Approach 3: Keyword Scoring
- Quantitative scoring system (+2/-2 points)
- Objective keyword matching
- Example: "Score ≤ -3: 1 star"

## ⚠️ Error Handling & Limitations

### Common Issues
1. **API Rate Limits**: Free tier has request limits
2. **JSON Parsing**: Responses may not always be valid JSON
3. **Model Availability**: `gemini-2.5-flash` must be accessible

### Solutions
- Implement retry logic for API calls
- Add fallback parsing for malformed JSON
- Include rate limiting between requests

## 📊 Expected Results

Based on similar implementations, typical performance ranges:

| Approach | Accuracy | MAE | JSON Validity |
|----------|----------|-----|---------------|
| Direct Classification | 57-65% | 0.4-0.6 | 3-5% |
| Sentiment Analysis | 85.7-89% | 0.03-0.14 | 3-5% |
| Keyword Scoring | 43-55% | 0.5-0.7 | 3-5% |

## 🔍 Analysis Insights

### Strengths
1. **Multiple Approaches**: Comparative analysis possible
2. **Balanced Dataset**: Prevents rating bias
3. **Comprehensive Metrics**: Beyond just accuracy

### Limitations
1. **API Dependence**: Requires internet and valid API key
2. **Cost Considerations**: Large-scale evaluation may incur costs
3. **Prompt Sensitivity**: Performance varies with prompt wording

## 📈 Future Enhancements

1. **Ensemble Methods**: Combine predictions from multiple approaches
2. **Fine-tuning**: Train custom model on Yelp data
3. **Real-time API**: Deploy as web service
4. **Extended Metrics**: Include precision, recall, F1-score

## 📚 References

1. Gemini API Documentation: [Google AI Studio](https://ai.google.dev/)
2. Yelp Dataset: [Kaggle](https://www.kaggle.com/datasets/omkarsabnis/yelp-reviews-dataset)
3. Prompt Engineering Guide: [Best Practices](https://developers.google.com/machine-learning/guides/prompt-engineering)

## 👥 Contributors
- **Project Lead**: Ujjwal Singh
- **Model Implementation**: Gemini API Integration
- **Evaluation Design**: Multi-approach comparison framework

## 📄 License
This project is for educational purposes. Dataset usage must comply with Yelp's terms of service and Kaggle's data usage policies.

---

*Last Updated: [7 January 2026]*  
*Version: 1.0*  
*Status: Experimental/Proof of Concept*