### Hi, I'm Priyanka 👋

AI/ML Engineer focused on LLMs, RAG and speech recognition. I built a bilingual voice assistant whose speech recognition and language model run on a laptop, and an interactive platform that teaches 25+ ML algorithms, and I helped build a RAG chatbot for university students. M.S. in Computer Science (Dec 2026).

💼 **Open to entry-level AI/ML engineer roles and internships.** Reach me at priyankapedduri05@gmail.com.

**🚀 Featured projects**

- **[Olvis](https://github.com/priya-ka-4/olvis)**: a hands-free English + Telugu voice assistant. Its speech recognition and language model run on a laptop CPU, with no GPU and no cloud LLM.
  - Two-stage Whisper language detector (a fast model first, a more accurate one only when unsure) tells English from Telugu, getting **38 of 39** test clips right
  - Wake word filtered by loudness and confidence to reject background speech. I also trained my own PyTorch wake-word model with synthetic voices, audio augmentation and hard-negative mining, and documented why it isn't live yet
  - Measured with wake-word recall, false wake-ups per hour, language accuracy and response time, including what didn't work
  - Local LLM (Gemma 3 4B via Ollama) with streamed replies; tested by my grandparents and their friends
  - *Python · faster-whisper · PyTorch · Ollama · CTranslate2 · Hugging Face models*
- **[Stress detection from wearable sensors](https://github.com/priya-ka-4/stress-detection-wearables)**: detects stress from heart, skin, breathing and motion signals (WESAD dataset) with **90.6% accuracy on people the model never saw**, using leave-one-subject-out testing against a baseline. It started as a class project, where I used statistical tests to show the original dataset had no learnable pattern, then rebuilt it on real sensor data. *Python · scikit-learn · SciPy · Pandas · Matplotlib*
- **[Hello, Algorithm](https://hello-algorithm.netlify.app)**: a game that teaches 25+ ML and RL algorithms (k-NN, decision trees, neural nets, k-means, Q-learning, DQN, actor-critic) by training a robot that really learns from you. [Repo](https://github.com/priya-ka-4/hello-algorithm)
- **[EyeTrack](https://github.com/priya-ka-4/eyetrack)**: a voice-guided home vision check in English, Spanish, Hindi, Telugu and Chinese. MediaPipe in the browser estimates your distance from the webcam, and a tumbling-E test gives a rough power estimate for each eye. *React · TypeScript · MediaPipe · Web Speech API.* Live demo coming soon.
- **[WordPower Rush](https://pri-p.itch.io/wordpower-rush)**: a voice-controlled 3D runner for learning vocabulary. [Play on itch.io](https://pri-p.itch.io/wordpower-rush) · [Repo](https://github.com/priya-ka-4/wordpower-rush) · *three.js · Web Speech API · PWA*

**🔬 Research**
- **University campus chatbot (Graduate Research Assistant):** a team-built campus assistant that answers student questions about research and housing. It retrieves answers from university documents (RAG with FAISS and BM25), and I worked on every part of it. It also uses the Mistral LLM for general questions, and helps students summarize classes, prepare for quizzes and work through assignments. *LangChain · LangGraph · FAISS · BM25 · FastAPI · Streamlit · Gradio.* (University research code, not public.)

**🛠️ Skills**
- **Languages:** Python · JavaScript · TypeScript · SQL · C++ · HTML/CSS
- **ML and AI:** Speech recognition (Whisper) · Local LLM inference · RAG · Embeddings · Reinforcement learning · Model evaluation
- **ML and LLM libraries:** PyTorch · scikit-learn · LangChain · LangGraph · FAISS · BM25 · faster-whisper · Ollama · Hugging Face
- **Data:** NumPy · Pandas · SciPy · Matplotlib · Seaborn
- **Apps and web:** FastAPI · Streamlit · Gradio · React · Vite · three.js · MediaPipe
- **Workflow:** Git · GitHub · Netlify · Linux command line

📫 [LinkedIn](https://www.linkedin.com/in/priyanka-pedduri-a91ba73a2) · priyankapedduri05@gmail.com
