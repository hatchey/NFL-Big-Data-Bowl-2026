# NFL-Big-Data-Bowl-2026
## Transformer Prediction Model on Sequences of Variable Lengths for Player Tracking NOTE: Work in progress
This repository contains code and documentation for a Transformer-based sequence prediction model developed for the 2026 NFL Big Data Bowl. The model leverages player tracking data from the moment the ball is snapped to the moment the pass is thrown to predict player movement trajectories while the ball is in the air.
## Project Overview
Predicting player movement during passing plays is a complex problem that requires modeling interactions between multiple players over sequences of variable length. This project applies modern Transformer architectures to learn these dependencies directly from tracking data, to forecast player's locations after the ball is released.
## Objectives
- Develop a Transformer-based model capable of handling variable-length tracking sequences
- Capture long-range spatial and temporal dependencies between players using self-attention
- Predict future player movement trajectories while the ball is in the air
- Evaluate model performance on real NFL player tracking data

## Dataset
- Input Tracking Data (input_2023_w[week].csv
  - Frame-by-frame player tracking data from between the snap of the ball to when the pass is thrown
- Output Tracking Data (output_2023_w[week].csv
  -Frame-by-frame player tracking data from when the ball is thrown to when it is caught or the pass hits the ground
  
## Data Preprocessing 
- Transformed tracking data into a sequence-based representation with dimensions:
 - Player to track per play x Frames x Features
- Included derived features such as:
  - Player x and y normalized position
  - Player velocity and acceleration
  - Orientation and direction of movement
  - Relative positioning between the player to track and other players
- Applied padding and masking to support variable-length sequences

## Model

This model is a sequence-to-sequence Transformer designed to predict player movement trajectories during the ball-in-air phase of a passing play. It consists of a Transfoerm encoder that processes varaible-length pre-throw tracking data an an autoregressive Transformer decoder that generates variable lengt hfuture player positions

### Encoder
- **Encoder**
  - **Input Projector Layer**
    -Player tracking features are projected into a shared latent space using a linear embedding layer:
      -Input: palyer spatial kinematic and contextual features
      - Output dimension: model dim
  - **Goal Conditioning Token**
    - A learned *goal token* is prepended to each sequence to condition the encoder on global play context:
      - Ball's Landing Position
      - Sequence Length
  - **Positional Encoding**
    - Sinusoidal positional encodings are adding to preserve temporal orderign of frames whil allowing variable-length sequences
  - **Transformer Encoder Stack**
    - Multiple Transformer encoder layers consisting of:
      - Multi-head self-attention to capture frame-to-frame interactions
      - Feedforward networks for nonlinear feature transformation
      - Residual connections and layer normalization for stable training
  - **Padding Masking
    - Encoder attention mask ensure padded frames do not influence learned representations
  
