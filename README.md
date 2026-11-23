# 📰 Fake News Detection System

A Streamlit app that trains four classifiers on news text (TF-IDF features) and shows each model's verdict plus a consensus, with confidence scores.

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-239120?style=for-the-badge&logo=plotly&logoColor=white)

## ✨ Features

- 🤖 **4 ML Models**: Logistic Regression, Decision Tree, Gradient Boosting, Random Forest
- 📊 **Interactive charts** with Plotly
- 🎯 **Consensus Prediction**: Combines predictions from all models
- 📈 **Confidence Scores**: Shows model confidence levels
- 💾 **Cached training**: models are trained once per server start (`st.cache_resource`)
- 🎨 **Custom styling** with CSS

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/TheSangamX/fake-news-detection.git
   cd fake-news-detection
   ```

2. **Create virtual environment** (recommended)
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   streamlit run streamlit_app.py
   ```

5. **Open your browser** to `http://localhost:8501`

### Quick Setup Script

For faster setup, you can use the included quick fix script:

```bash
python quick_fix.py
```

## 🌐 Deployment

The app runs on [Streamlit Community Cloud](https://share.streamlit.io):

1. Fork this repository.
2. On share.streamlit.io, click **New app** and pick your fork.
3. Set the main file path to `streamlit_app.py` and deploy.

## 📊 Dataset

Two CSV files from the public fake and real news dataset:
- **Fake.csv**: 23,481 fake news articles
- **True.csv**: 21,417 real news articles

## 🧠 Machine Learning Models

### Model Architecture

1. **Text Preprocessing**
   - Lowercasing
   - URL removal
   - HTML tag removal
   - Punctuation removal
   - Number removal

2. **Feature Extraction**
   - TF-IDF Vectorization
   - Max features: 5,000

3. **Models Used** (scikit-learn defaults, `random_state=42`)
   - **Logistic Regression**
   - **Decision Tree**
   - **Gradient Boosting**
   - **Random Forest**

The app trains on a 75/25 split of the data and shows each model's test accuracy; see [Model Performance](#-model-performance) for the notebook's numbers and what they can and can't tell you.

## 🔧 Configuration

### Streamlit Configuration

The app includes a `.streamlit/config.toml` file for customization:

```toml
[theme]
primaryColor = "#1f77b4"
backgroundColor = "#ffffff"
secondaryBackgroundColor = "#f0f2f6"
textColor = "#262730"

[server]
runOnSave = true
```

### Environment Variables

You can set these environment variables:

- `STREAMLIT_SERVER_PORT`: Port number (default: 8501)
- `STREAMLIT_SERVER_ADDRESS`: Server address (default: localhost)

## 📁 Project Structure

```
fake-news-detection/
│
├── streamlit_app.py           # The Streamlit app
├── fake-news-detection.ipynb  # Notebook where the models were first trained and compared
├── requirements.txt           # Python dependencies
├── Fake.csv / True.csv        # Datasets
├── manual_testing.csv         # Held-out rows for trying the app by hand
├── error_checker.py, quick_fix.py  # Helper scripts
└── README.md
```

## 🔧 Technical Details

### Models Used
- **Logistic Regression**: Linear classification for baseline performance
- **Decision Tree**: Rule-based classification with interpretable results
- **Gradient Boosting**: Ensemble method for improved accuracy
- **Random Forest**: Robust ensemble of decision trees

### Text Preprocessing
- Lowercase conversion
- URL removal
- HTML tag removal
- Punctuation removal
- Number removal
- Special character cleaning

### Features
- **TF-IDF Vectorization**: Converts text to numerical features
- **Confidence Scoring**: Provides prediction certainty
- **Consensus Voting**: Combines multiple model predictions

## 🎯 Usage

1. **Input Text**: Paste or type the news article you want to analyze
2. **Click Analyze**: The system will process the text through all models
3. **View Results**: See individual model predictions and consensus verdict
4. **Interpret Confidence**: Higher confidence indicates more certain predictions

## 📊 Model Performance

Test accuracy from the notebook (75/25 split, 11,220 test articles):

| Model | Accuracy |
|---|---|
| Logistic Regression | 98.5% |
| Decision Tree | 99.7% |
| Gradient Boosting | 99.7% |
| Random Forest | 98.8% |

**Read these numbers with care.** 21,234 of the 21,417 real articles start with a Reuters dateline ("WASHINGTON (Reuters) -"), against 3 of the 23,481 fake ones, so the models can score well by spotting the source style rather than judging the content. Expect lower accuracy on news from other outlets.

## ⚠️ Important Notes

- This tool is for educational and research purposes
- Always verify news from multiple credible sources
- The models are trained on specific datasets and may have limitations
- Consider the confidence scores when interpreting results

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 🆘 Support

If you encounter any issues:
1. Check that all CSV files are in the correct location
2. Ensure all dependencies are installed correctly
3. Verify Python version compatibility (3.7+)
4. Check Streamlit Cloud deployment logs for errors

## 🔮 Future Enhancements

- Additional ML models (Neural Networks, BERT)
- Real-time news feed integration
- Multi-language support
- Advanced visualization dashboards
- API endpoint for integration
- Mobile-responsive design improvements

---

Made with ❤️ using Streamlit and scikit-learn