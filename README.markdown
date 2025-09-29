# Sentiment Analysis App

**simple and interactive Sentiment Analysis App** built with **Streamlit** and Using by **PipleLine from Transformers**. Enter any text to instantly get its **sentiment** (Positive, Negative) with a **confidence score**. Perfect for analyzing reviews, social media, or your own text! 

---

## Features
- **Real-Time Analysis**: Fast sentiment detection using a pre-trained NLP model.
- **AI-Powered**: Built with Hugging Face `transformers` for accuracy.
- **User-Friendly**: Clean Streamlit interface, easy to use. 
- **Lightweight**:Runs locally or on Google Colab with Ngrok.

---

## Use Cases
- **Social Media**: Gauge sentiment in tweets or comments. 
- **Business**: Analyze customer feedback or reviews. 
- **Content Creation**: Check how your text feels before sharing. 
- **Learning**: Explore NLP and Streamlit with this project. 

---

## Run on Google Colab with Ngrok
1. **Install Dependencies**  
   In a Colab cell:  
   ```bash
   !pip install streamlit pyngrok transformers
   ```

2. **Set Up Ngrok**  
   Get your auth token from [ngrok.com](https://ngrok.com):  
   ```bash
   !ngrok authtoken YOUR_AUTH_TOKEN
   ```

3. **Run the App**  
   ```bash
   from pyngrok import ngrok
   !streamlit run app.py &>/dev/null&
   public_url = ngrok.connect(8501)
   print("App live at:", public_url)
   ```

   Click the Ngrok URL to use the app!