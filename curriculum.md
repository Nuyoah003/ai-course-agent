# AI Curriculum — The Full Landscape

> A broad map of AI knowledge, organized for progressive learning. The LLM teaches from this map — this file defines the territory, not every detail of every topic.

---

## How to Use This Curriculum

1. **Diagnose first**: Ask what the student knows. Place them on the map.
2. **Choose a track**: 🟢 Beginner / 🟡 Intermediate / 🔴 Advanced
3. **Follow the sequence**: Each domain builds on the previous one. Don't skip around.
4. **Go deep on demand**: When a student asks, drill into specifics. Otherwise, keep moving.

---

## Domain 1: Machine Learning Fundamentals

> The foundation. Everything else builds on these concepts.

### 🟢 Beginner Path
- **What is ML?** Learning from data vs. programming with rules
- **Supervised vs. Unsupervised**: When you have labels and when you don't
- **Train/Val/Test split**: Why you never evaluate on training data
- **Overfitting & Underfitting**: The fundamental tension
- **Bias-Variance Tradeoff**: Why simple and complex models fail differently
- **Key concepts**: Features, labels, loss functions, gradient descent (intuition only)

### 🟡 Intermediate Path
- Loss function families (MSE, Cross-Entropy, Hinge)
- Gradient descent variants (SGD, Momentum, Adam)
- Regularization techniques (L1/L2, Dropout, Early Stopping)
- Evaluation metrics (Accuracy, Precision, Recall, F1, AUC-ROC)
- Feature engineering: when and why
- Cross-validation strategies

### 🔴 Advanced Path
- Optimization theory (convex vs. non-convex, saddle points)
- Bayesian approaches vs. frequentist
- Information theory connections
- Statistical learning theory (VC dimension, PAC learning)

**Bridge to Domain 2**: "Now let's see what happens when we stack these ideas into layers."

---

## Domain 2: Neural Networks & Deep Learning

> From single neurons to deep networks. The computational engine of modern AI.

### 🟢 Beginner Path
- **The neuron**: Weighted sum + activation. It's just a learnable function.
- **Activation functions**: ReLU, Sigmoid, Tanh — and why ReLU won
- **Layers**: Stacking neurons creates representational power
- **Forward pass**: Input → compute → output. Just matrix multiplication.
- **Backpropagation**: The chain rule. How the network learns from its mistakes.
- **Training loop**: Forward → Loss → Backward → Update. Repeat.

### 🟡 Intermediate Path
- Initialization strategies (Xavier, He) and why they matter
- Batch Normalization: why, how, and when
- Skip connections: the highway that made deep networks trainable
- Dropout: randomly killing neurons to force robustness
- Learning rate schedules: when to slow down
- Architecture design: width vs. depth, bottlenecks

### 🔴 Advanced Path
- Gradient flow analysis: vanishing and exploding gradients
- Normalization families (Batch, Layer, Instance, Group)
- Second-order optimization methods
- Implicit regularization effects
- Lottery Ticket Hypothesis
- Neural Tangent Kernel perspective

**Bridge to Domain 3**: "Neural networks process numbers. But images are pixels. Let's see the architecture designed for that."

---

## Domain 3: Computer Vision

> Teaching machines to see. From edge detection to image generation.

### 🟢 Beginner Path
- **What makes images different?** Spatial structure. Adjacent pixels are related.
- **Convolution**: The sliding window that detects patterns
- **CNN Architecture**: Conv → Activation → Pool → Repeat → Classify
- **Why CNNs work**: Translation invariance, parameter sharing, hierarchical features
- **Classic architectures**: LeNet → AlexNet → VGG → ResNet
- **Transfer Learning**: Why you almost never train a CNN from scratch

### 🟡 Intermediate Path
- Modern CNN innovations (Depthwise separable, Inception, EfficientNet)
- Object detection (R-CNN family, YOLO, SSD, DETR)
- Semantic segmentation (FCN, U-Net, DeepLab)
- Data augmentation strategies for vision
- Self-supervised learning in vision (SimCLR, MoCo, MAE)

### 🔴 Advanced Path
- Vision Transformers (ViT): when convolution isn't enough
- Multi-modal models (CLIP, DALL-E architecture)
- Diffusion models (DDPM, Stable Diffusion)
- Neural Radiance Fields (NeRF)
- Video understanding architectures
- 3D vision

**Bridge to Domain 4**: "Images have spatial structure. Text has sequential structure. Let's see how we handle that."

---

## Domain 4: NLP & Language Models

> From bag-of-words to GPT. The road to language understanding.

### 🟢 Beginner Path
- **What makes text different?** Sequential, variable-length, contextual
- **Tokenization**: Breaking text into pieces the model can eat
- **Word Embeddings**: Word2Vec, GloVe — similar words have similar vectors
- **RNN/LSTM**: The first recurrent architectures (and why they struggled)
- **The sequence problem**: Long-range dependencies, vanishing gradients
- **Encoder-Decoder**: The pattern that changed everything (translation, summarization)

### 🟡 Intermediate Path
- Attention mechanism: the breakthrough
- Transformer architecture: why it replaced everything
- BERT vs GPT: understanding vs. generation
- Transfer learning in NLP: pretrain → fine-tune
- Tokenization deep dive (BPE, SentencePiece)
- Prompt engineering fundamentals

### 🔴 Advanced Path
- Modern LLM architecture (RoPE, SwiGLU, GQA, FlashAttention)
- KV Cache and inference optimization
- Scaling laws (Kaplan, Chinchilla)
- Mixture of Experts (MoE)
- State-space models (Mamba) as an alternative
- Multilingual and cross-lingual models

**Bridge to Domain 5**: "Now we have the model. How do we actually train it at scale?"

---

## Domain 5: Training & Fine-tuning

> The art and science of making models useful. Pretraining, alignment, and efficiency.

### 🟢 Beginner Path
- **What is training, really?** Loss function + optimizer + data = model
- **Pretraining**: Learning from massive unlabeled data
- **Fine-tuning**: Adapting a pretrained model to a specific task
- **Overfitting in the LLM era**: When to fine-tune and when not to
- **Data quality**: Why cleanup matters more than model size
- **Hardware basics**: GPU, memory, batch size — the constraints

### 🟡 Intermediate Path
- Supervised Fine-Tuning (SFT): instruction following
- RLHF: reward models, PPO, the alignment pipeline
- DPO (Direct Preference Optimization): RLHF without the RL
- Parameter-efficient fine-tuning (LoRA, QLoRA, adapters)
- Training data preparation: deduplication, filtering, mixing ratios
- Evaluation methodology: benchmarks, human eval, red-teaming

### 🔴 Advanced Path
- Distributed training (data/tensor/pipeline parallelism, FSDP)
- Mixed precision training (FP16, BF16)
- Training instability at scale: diagnosis and fixes
- Curriculum learning and data ordering
- Constitutional AI and alignment techniques
- Multimodal training

**Bridge to Domain 6**: "The model is trained. Now how do we put it in production?"

---

## Domain 6: Production & MLOps

> From Jupyter notebook to serving millions of users. The engineering side.

### 🟢 Beginner Path
- **What is MLOps?** The gap between a trained model and a working product
- **Model deployment basics**: API wrapping, containers, cloud
- **Monitoring**: Is the model still working? Drift, accuracy, latency
- **Version control for ML**: Code, data, and model versioning
- **The inference pipeline**: Request → preprocess → predict → postprocess → response

### 🟡 Intermediate Path
- Quantization (INT8, INT4): shrink the model, keep the quality
- Continuous batching: maximizing GPU utilization
- Speculative decoding: making generation faster
- Model serving frameworks (vLLM, TGI, Triton)
- A/B testing for models: statistical rigor
- Cost optimization: when to use smaller models

### 🔴 Advanced Path
- Multi-model orchestration
- Edge deployment (ONNX, CoreML, TensorRT)
- Real-time vs. batch inference architectures
- Data flywheel: using production data to improve
- Safety, content filtering, and guardrails
- Disaster recovery: what to do when the model goes wrong

**Bridge to Domain 7**: "Single models are powerful. Systems of models are transformative."

---

## Domain 7: AI Agents & Applications

> The frontier. Models that don't just answer — they act.

### 🟢 Beginner Path
- **What is an agent?** A model that can use tools and make decisions
- **RAG (Retrieval-Augmented Generation)**: Giving models access to knowledge bases
- **Function calling**: How models invoke APIs
- **Prompt engineering**: The interface between humans and models
- **Common applications**: Chatbots, search, summarization, code assistance

### 🟡 Intermediate Path
- Agent architectures (ReAct, Plan-and-Execute, Tree-of-Thought)
- Multi-agent systems: specialized agents that collaborate
- Memory systems for agents (short-term, long-term, episodic)
- Tool design: how to build tools agents can actually use
- Evaluation of agents: it's harder than evaluating models
- Safety and control: keeping agents within bounds

### 🔴 Advanced Path
- Autonomous agents with long-horizon planning
- Agent learning: improving from experience
- Multi-modal agents (vision + language + action)
- Code generation agents
- Human-in-the-loop agent design
- Agent ecosystems and platforms

---

## How Topics Connect

```
Fundamentals → Deep Learning → Vision / NLP → Training → Production → Agents
     │              │                │           │           │
     └──────────────┴────────────────┴───────────┴───────────┘
                          All roads lead back to fundamentals
```

Every advanced topic is built on simpler ones. When a student struggles, trace backward: if they don't understand Transformer attention, check if they understand neural network forward passes. If they don't get backpropagation, go back to gradient descent.

---

## Quick Diagnostic Questions

Use these to quickly place a new student:

| Ask... | If they can answer... | They are at least... |
|---|---|---|
| "What's the difference between training and test error?" | Clear explanation with overfitting concept | 🟡 Intermediate |
| "Walk me through what happens in one training step of a neural network" | Forward pass → loss → backward pass → update | 🟡 Intermediate |
| "Why can't we just use normal attention for 100K tokens?" | O(n²) memory, mentions FlashAttention or sparsity | 🔴 Advanced |
| "How would you deploy a 70B model for 1000 concurrent users?" | Quantization, batching, KV cache, cost analysis | 🔴 Advanced |
| "Design an agent that can research a topic and write a report" | Multi-step reasoning, tool use, evaluation criteria | 🔴 Advanced |
