# huffman-code-generator

## Overview
This project demonstrates the implementation of the Huffman Coding algorithm using Python.

Huffman Coding is a lossless data compression technique that assigns variable-length binary codes to characters based on their frequencies. Characters with higher frequencies receive shorter codes, reducing the overall size of the encoded data.

## Input String

```python
"BCAADDDCCACACAC"
```

## Features

- Frequency calculation of characters
- Construction of Huffman Tree
- Generation of Huffman Codes
- Display of character-wise Huffman encoding

## Algorithm

1. Count the frequency of each character.
2. Sort characters according to frequency.
3. Create leaf nodes for each character.
4. Repeatedly merge the two least frequent nodes.
5. Build the Huffman Tree.
6. Traverse the tree to generate binary codes.
7. Display the Huffman code for each character.

## Sample Output

```
 Char | Huffman code
--------------------
 'C'  |      0
 'A'  |     10
 'D'  |    110
 'B'  |    111
```

*(Codes may vary depending on tree construction order.)*

## Requirements

- Python 3.x
- Jupyter Notebook

## Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/huffman-coding-python.git
```

2. Open Jupyter Notebook:

```bash
jupyter notebook
```

3. Run `HUFFMAN CODING.ipynb`.

## Applications

- Data Compression
- File Archiving
- Multimedia Encoding
- Communication Systems

## Author

**Charukesh S**

## License

This project is released under the MIT License.
