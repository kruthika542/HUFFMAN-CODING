# Huffman Coding

## Aim
To implement Huffman Coding using Python to compress data by assigning variable-length binary codes to characters based on their frequency of occurrence.

## Software Required
1. Anaconda
2. Python 3.7

## Algorithm

**Step 1:** Get the input string.

**Step 2:** Calculate the frequency of occurrence of each character.

**Step 3:** Create tree nodes for each character and its frequency.

**Step 4:** Construct the Huffman Tree by repeatedly combining the two nodes with the lowest frequencies.

**Step 5:** Generate Huffman codes by traversing the tree. Assign `0` to the left branch and `1` to the right branch.

**Step 6:** Print each character and its corresponding Huffman code.

## Program

```
input_string = "coffee coffee"
```
# Calculate frequency of each character
```
frequency = {}

for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1
```
# Create tree nodes
```
nodes = [[char, freq] for char, freq in frequency.items()]
```
# Build Huffman Tree
```
while len(nodes) > 1:
    nodes = sorted(nodes, key=lambda x: x[1])

    left = nodes.pop(0)
    right = nodes.pop(0)

    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

huffman_tree = nodes[0]
```
# Generate Huffman Codes
```
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):
        huffman_codes[tree[0]] = code if code else "0"
    else:
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)
```
# Display Huffman Codes
```
print("Huffman Codes:")

for char, code in huffman_codes.items():
    print(char, ":", code)
```
# Encode the input string
```
encoded_string = ""

for char in input_string:
    encoded_string += huffman_codes[char]

print("\\nOriginal String:", input_string)
print("Encoded String:", encoded_string)
print("Original Size:", len(input_string) * 8, "bits")
print("Compressed Size:", len(encoded_string), "bits")
```

## Output

<img width="287" height="177" alt="image" src="https://github.com/user-attachments/assets/46972782-8678-4513-845a-54045ba3e78d" />

## Result
Thus, Huffman Coding was successfully implemented using Python to demonstrate data compression through variable-length binary codes.
