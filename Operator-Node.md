## **ACos Node**

![](images/nodes/operators/AcosNode.png)

acos(input) Returns the arccosine of the specified value.

## **Asin Node**

![](images/nodes/operators/AsinNode.png)

asin(input) Returns the arcsine of the specified value.

## **ATan Node**

![](images/nodes/operators/AtanNode.png)

atan(input). Returns the arctangent of the specified value.

## **Abs Node**

![](images/nodes/operators/AbsNode.png)

abs(input). Returns the absolute value of the specified value.

## **Add Node**

![](images/nodes/operators/AddNode.png)

output = A+B. Return value by adding A to B.

## **Average Node**

![](images/nodes/operators/AverageNode.png)

return average value of input A and B.

## **Ceil Node**

![](images/nodes/operators/CeilNode.png)

ceil(input). Returns the smallest integer value that is greater than or equal to the specified value.

## **Clamp Node**

![](images/nodes/operators/ClampNode.png)

clamp(input,min,max). Clamps the specified value to the specified minimum and maximum range.

## **Cos Node**

![](images/nodes/operators/CosNode.png)

cos(input). Returns the cosine of the specified value.

## **Ddx Node**

![](images/nodes/operators/DdxNode.png)

ddx(input). Returns the partial derivative of the specified value with respect to the screen-space x-coordinate.


## **Ddy Node**

![](images/nodes/operators/DdyNode.png)

ddy(input). Returns the partial derivative of the specified value with respect to the screen-space y-coordinate.

## **Distance Node**

![](images/nodes/operators/DistanceNode.png)

distance(A,B) — calculate the distance between two points.

## **Divide Node**

![](images/nodes/operators/DivideNode.png)

output = A / B. Return value A divide by B.

## **Dot Node**

![](images/nodes/operators/DotNode.png)

dot(A,B) — calculate the dot product of two vectors

## **Exp2 Node**

![](images/nodes/operators/Exp2Node.png)

exp2(input) — return 2 raised to the power of the parameter

## **Exp Node**

![](images/nodes/operators/ExpNode.png)

exp(input) — return the natural exponentiation of the parameter

## **Floor Node**

![](images/nodes/operators/FloorNode.png)

floor(input) — find the nearest integer less than or equal to the parameter.

## **Fmod Node**

![](images/nodes/operators/FmodNode.png)

fmod(A,B) — compute value of one parameter modulo another. 

## **Frac Node**

![](images/nodes/operators/FracNode.png)

frac(input) - Returns the fractional (or decimal) part of input; which is greater than or equal to 0 and less than 1.

## **Fwidth Node**

![](images/nodes/operators/FwidthsNode.png)

fwidth(input) — return the sum of the absolute value of derivatives in x and y. Available only in the fragment shader, these functions return the sum of the absolute derivatives in x and y using local differencing for the input argument p. fwidth is equivalent to abs(dFdx(p)) + abs(dFdy(p)) .

## **Inverse Node**

![](images/nodes/operators/InverseNode.png)

inverse(input) — calculate the inverse of a matrix. inverse returns the inverse of the matrix m. The values in the returned matrix are undefined if m is singular or poorly-conditioned (nearly singular).

## **Length Node**

![](images/nodes/operators/LengthNode.png)

length(input). Calculate the length of a vector.

## **Lerp Node**

![](images/nodes/operators/LerpNode.png)

lerp(A,B,t) linearly interpolate between two values. lerp performs a linear interpolation between x and y using a to weight between them. The return value is computed as x*(1−a)+y*a.

## **Log Node**

![](images/nodes/operators/LogNode.png)

log(input). Return Log value of input.

## **Log10 Node**

![](images/nodes/operators/Log10Node.png)

log10(input). Return log10 value of input.

## **Log2 Node**

![](images/nodes/operators/Log2Node.png)

log2(input). Return log2 value of input.

## **Max Node**

![](images/nodes/operators/MaxNode.png)

max(A,B). Return maximum value of A and B.

## **Min Node**

![](images/nodes/operators/MinNode.png)

min(A,B). Return minimum value of A and B.

## **Mul Node**

![](images/nodes/operators/MulNode.png)

input = mul(A,B). Return A multiply by B.

## **Multiply Node**

![](images/nodes/operators/MultiplyNode.png)

output = A * B. Return value A multiply by B.

## **Normalise Node**

![](images/nodes/operators/NormaliseNode.png)

normalize(input) — calculates the unit vector in the same direction as the original vector. normalize returns a vector with the same direction as its parameter, v, but with length 1.

## **One divide by Node**

![](images/nodes/operators/OneDivideByNode.png)

output = 1 / input. Return value of One divde by input. 

## **One minus Node**

![](images/nodes/operators/OneMinusNode.png)

output = 1 - input. Return value of One minus input. 

## **Radians Node**

![](images/nodes/operators/RadiansNode.png)

radians(input) — convert a quantity in degrees to radians.

## **Round Node**

![](images/nodes/operators/RoundNode.png)

round(input) — find the nearest integer less than or equal to the parameter. round returns a value equal to the nearest integer to x. The fraction 0.5 will round in a direction chosen by the implementation, presumably the direction that is fastest. This includes the possibility that round(x) returns the same value as roundEven(x) for all values of x.

## **Sign Node**

![](images/nodes/operators/SignNode.png)

sign(input) — extract the sign of the parameter. sign returns -1.0 if x is less than 0.0, 0.0 if x is equal to 0.0, and +1.0 if x is greater than 0.0.

## **Sin Node**

![](images/nodes/operators/SinNode.png)

sin(input) — return the sine of the parameter

## **Smoothstep Node**

![](images/nodes/operators/SmoothstepNode.png)

smoothstep(A,B,t) — perform Hermite interpolation between two values. smoothstep performs smooth Hermite interpolation between 0 and 1 when edge0 < x < edge1. This is useful in cases where a threshold function with a smooth transition is desired. 

## **Sqrt Node**

![](images/nodes/operators/SqrtNode.png)

sqrt(input) — return the square root of the parameter

## **Step Node**

![](images/nodes/operators/StepNode.png)

step(A,B) — generate a step function by comparing two values

## **Subtract Node**

![](images/nodes/operators/SubtractNode.png)

output = A-B. Return A subtract by B.

## **Trunc Node**

![](images/nodes/operators/TruncNode.png)

trunc(input) — find the nearest integer less than or equal to the parameter.