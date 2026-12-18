# Membership Inference Attack (MIA)

## Introduction

- attack against [[machine Learning as a Service (MLaaS) | MLaaS]] 
	- to find out, if a input output pair $(x, f(x))$ was part of the initial trainingsset
	- only possible because of the <mark style="background: #FFB86CA6;">Generalization Gap</mark>
		- the difference between the trainings accuracy and the test accuracy
		- highly dependent on the complexity and [[Kapazität]] of the model

## Binary classifier-based MIA

- train shadow models to substitute the target model
- make a data set from both the trainings and test data
- train a binary classifier to classify the difference between trainings and test data

- Getting the shadow data
	1. Model-based synthesis
		- generate data pairs from the target model
	2. Statistic-based synthesis
		- if you have knowledge of the prior data distribution
		- generate data directly from the distributions

## Metrics-based MIA

- infer the membership based on metrics
1. correctness-based
	- if the query can be correctly classified -> member
2. loss-based
	 - the loss of a trainings data sample is lower then from a test data sample
	 - if the loss is smaller than a threshold $\tau$ -> member
3. Confidence-based
	- confidence score is higher on a trainings data sample
	- if the confidence is higher than a threshold $\tau$ -> member
4. Entropy-based 
	- entropy is lower on the prediction vektor of a trainings data sample
	- if the entropy is lower than a threshold $\tau$ -> member
	- entropy is flawed, because wrong prediction with high confidence result in low entropy
	- $H(\hat{p}(y|x)) = -\sum p_i log(p_i)$ 
5. Modified prediction entropy based
	-  modify entropy with ground truth labels
	- $MH(\hat{p}(y | x), y_t) = -(1 - p_{y_t}) log(1 - p_{y_t})- \sum_{i \neq y_t} p_i log(1 - p_i)$

## Defense against MIA

- <mark style="background: #FFB86CA6;">confidence score masking</mark>
	- makes shadow training worse (but not impossible)
	- add noise to the output or only return label 
- avoid overfitting through [[Regularisierung]]
	- <mark style="background: #FFB86CA6;">adverserial regularization</mark>
		- train a second attack model that tries to classify members
		- minimize maximum gain of the attack model
- Destillation of membership privacy
	- you have both private labeled data and unlabeled reference data from the same distribution
	- train a unsafe model on the labeled data
	- use it to pick examples from the reference data with low entropy
	- train a safe model only on the reference data
---

Origin: ML Security Lecture
References: [[ML in IT security]]
Tags: 
Created: 27.02.2026

