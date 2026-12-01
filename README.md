Statement: Investigating how different generative models such as GPT, Claude, and Gemini are using memorization or true reasoning to solve logic problems and the effect of various prompt forms on the accuracy of the answer.
Proposed Approach: Model evaluation study. I will employ zero-shot and chain-of-thought prompts with different state-of-the-art models and analyze the results in terms of accuracy and logic. 
Data Sources: A set of carefully chosen publicly available logic problems and word math problems (Kaggle or Hugging Face).

To run the code
1 Open the Notebook using Google Colab.
2 Create a Gemini API key through Google AI Studio.
3 In Google Colab, open the Secrets panel and add a secret named GEMINI_API_KEY.
4 Enter your own API key as the secret value and enable notebook access.
5 Make sure the required CSV files are available.
6 Select Runtime → Run all to execute the experiment.

Objectives
Compare how two different AI's response to different types of questions like math or logic
Evaluate model performance using accuracy and how they respond
One using a API, the other is using no API

Data Set
Created 6 sample questions to test.
Using Google's API to answer the questions given.
Having to manually insert the questions into ChatGPT for the results.

Methodology 
Two AI models: Gemini and ChatGPT
Two methods of answering: Zero shot and Chain of thought
Three questions styles: Novel, Benchmark, and Modified
Two questions: Logic and Math

Setback
Using only one API (Gemini) to have better answers to the test. Had to type the questions into ChatGPT to answer the questions.

The PowerPoint given has a voice recording in it
