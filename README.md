# Parallel-CNN-Transformer-Video-Activity-Recognition
A novel two-stream architecture for Video Activity Recognition (VAR) combining Parallel 3D CNNs and Transformer-based Spatio-Temporal Tokens for superior performance on UCF datasets.

✨ Core Model and Novelty
The primary innovation of this work is the Parallel 3D CNN + Transformer Architecture, a hybrid model designed for optimal Spatio-Temporal feature fusion and enhanced contextual understanding in video data.

Dual-Stream Architecture
The network is comprised of two distinct streams whose processed feature vectors are concatenated via a fusion technique for final classification.



3D CNN Stream: Employs (2+1)D CNNs and Residual Blocks to efficiently extract localized spatial features (e.g., edges, shapes) and model their short-range evolution across time.




Transformer Stream: Utilizes a Tubelet Embedding strategy to create spatio-temporal tokens. The embedded tokens are processed by a multi-headed self-attention mechanism to capture long-range dependencies and global contextual information across the video sequence.



Tubelet Embedding Concept
Instead of standard frame sampling, we use Tubelet Embedding to integrate both spatial and temporal information directly into the token representations before passing them to the Transformer Encoder.


📈 Superior Performance and Comparative Results
The model underwent rigorous evaluation across four diverse benchmark datasets (UCF11, UCF50, UCF101, and UCF Crime). The results below demonstrate the significant performance gains achieved by our parallel hybrid approach compared to individual architectures.
