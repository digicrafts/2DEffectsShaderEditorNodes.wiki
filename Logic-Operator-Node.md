## **Boolean Compare Node**

![](images/nodes/logic/BooleanLogicNode.png)

Boolean compare.

|Port|Description|
|----|-----------|
|Logic input|Input true force logic value.|
|True input|The value direct to output if logic is true.|
|False input|The value direct to output if logic is false.|
|Output|Selected value from input.|


## **Equal Compare Node**

![](images/nodes/logic/EqualLogicNode.png)

Compare A and B if equal.

|Port|Description|
|----|-----------|
|Input A|Input value A.|
|Input B|Input value B.|
|True input|The value direct to output if A equal B is true.|
|False input|The value direct to output if A noequal B is false.|
|Output|Selected value from input.|


## **Greater Compare Node**

![](images/nodes/logic/GreaterLogicNode.png)

Compare A and B if A greater than B.

|Port|Description|
|----|-----------|
|Input A|Input value A.|
|Input B|Input value B.|
|True input|The value direct to output if A greater B is true.|
|False input|The value direct to output if A not greater B is false.|
|Output|Selected value from input.|


## **Not Equal Compare Node**

![](images/nodes/logic/NotEqualLogicNode.png)

Compare A and B if they are not equal.

|Port|Description|
|----|-----------|
|Input A|Input value A.|
|Input B|Input value B.|
|True input|The value direct to output if A noequal B is true.|
|False input|The value direct to output if A equal B is false.|
|Output|Selected value from input.|


## **Smaller Compare Node**

![](images/nodes/logic/SmallerLogicNode.png)

Compare A and B if A < B.

|Port|Description|
|----|-----------|
|Input A|Input value A.|
|Input B|Input value B.|
|True input|The value direct to output if A smaller than B.|
|False input|The value direct to output if A not smaller than B.|
|Output|Selected value from input.|



## **If Compare Node**

![](images/nodes/logic/IfLogicNode.png)

Create a if case logic. This will add if/else statements in shader instead of using ?: operator.

|Port|Description|
|----|-----------|
|Logic input|Input true force logic value.|
|True input|The nodes connect to this input will put inside the block of "if" statments.|
|False input|The nodes connect to this input will put inside the block of "else" statments.|
|Output|The caluclated value of the corresponding statments.|