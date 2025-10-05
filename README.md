#Vinod Kumar Reddy Devanapalli
#700769472

Q1) 
Hidden pre-activations z_hidden = [0.6 0.7]
Hidden activations a_hidden = [0.64565631 0.66818777]
Output pre-activation z_out = 0.6070561269532382
Output activation y = 0.6472689727310178
Binary cross-entropy loss (t=1): 0.4349933479457763

Q2) 
x=[0, 0] -> hidden acts=[0. 0. 0.], z_out=-0.500, y=0
x=[0, 1] -> hidden acts=[0.5 0.  0. ], z_out=0.000, y=0
x=[1, 0] -> hidden acts=[0.5 0.  0.5], z_out=0.500, y=1
x=[1, 1] -> hidden acts=[1.5 0.5 0. ], z_out=0.000, y=0

Q3)
Decision boundary: w1*x1 + w2*x2 + b = 0 => 1*x1 -2*x2 + 1 = 0
Classifications: [((2.0, 1.0), 1, 1), ((1.0, 3.0), 0, 0), ((3.0, 2.0), 1, 0), ((0.0, 1.0), 0, 0)]
Mistakes: [(array([3., 2.]), 1, 0)]
Perceptron loss (number of mistakes): 1
First mistake on x= [3. 2.] t= 1 y= 0
Updated weights w_new = [ 2.5 -1. ] b_new = 1.5

Q4)
Layer1 pre-activations: [ 3.  -0.8]
Layer1 activations: [0.95257413 0.31002552]
Layer2 pre-activations: [ 0.89756137 -0.47355116]
Layer2 activations: [0.71044811 0.38377608]
Output pre-activation: 0.5499168129822275
Output activation: 0.634116290771513

