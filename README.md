# Backward Chaining 
 
# Aim: 
To implement Backward Chaining to check if a goal can be deduced from rules. 
 
# Algorithm: Backward Chaining 
1. Start from the goal. 

2. Look for rules where the goal is the conclusion. 

3. Recursively try to prove all premises. 

4. If all premises are proven using known facts, the goal is achieved. 
 
# Program: 
```c
rules = { 
    'B': ['A'], 
    'C': ['B'] 
} 
facts = set(['A']) 
goal = 'C' 
def backward_chaining(goal, rules, facts): 
    if goal in facts: 
        return True 
    if goal not in rules: 
        return False 
    for premise in rules[goal]: 
        if not backward_chaining(premise, rules, facts): 
            return False 
    return True 
if backward_chaining(goal, rules, facts): 
    print("Goal", goal, "is entailed.") 
else: 
    print("Goal", goal, "is NOT entailed.") 
 ```

# Output: 
Goal C is entailed.
