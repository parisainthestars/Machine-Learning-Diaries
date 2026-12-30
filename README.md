# Machine-Learning-Diaries

In these courses, I learned how models make predictions and what helps them generalize to new data. I also studied how the structure of the data shapes the design of a neural network. My project on **machine unlearning** in ML, explored what a model can still generate after training it to forget.


Each folder has its own README with more details about the coursework, experiments, and results.

---
## Courses and projects

- [**Pattern Recognition**](./Pattern-Recognition-Course/)  
  I learned how **Bayesian decision theory** accounts for the cost of different classification errors. I also studied how **VC dimension** and **uniform convergence** help explain when training error is a good estimate of prediction error.

- [**Machine Learning**](./Machine-Learning-Course/)  
  I learned how **regularization** helps prevent overfitting. I used kernels to train **support vector machines** with nonlinear decision boundaries. In my work on **machine unlearning**, I studied whether membership inference could still identify samples marked for removal.

- [**Deep Learning**](./Deep-Learning-Course/)  
  I learned how **self-attention** connects words in a sentence or patches in an image. In **graph neural networks**, I studied how nodes learn from their neighbors through message passing. I also explored **adversarial robustness** and learned how to fine-tune language models with **LoRA**.

- [**Selective Amnesia in Conditional VAEs**](./Targeted-Forgetting-on-Generative-Models/)  
  I trained a conditional VAE to forget selected digits. I used **generative replay** and **elastic weight consolidation** to preserve its ability to draw the others. An **adversarial model inversion attack** showed that I could still recover the targeted digits without changing the model’s weights.

