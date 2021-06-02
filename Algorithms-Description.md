# Algorithms
- [Huffman](#huffman)
- [LZ77](#lz77)
- [LZW](#lzw)
- [Deflate](#deflate)

<a name="huffman"/>

# Huffman
Huffman coding is a lossless data compression algorithm. The idea is to assign variable-length codes to input characters, lengths of the assigned codes are based on the frequencies of corresponding characters. The most frequent character gets the smallest code and the least frequent character gets the largest code.

### Short specification
Using the Huffman Coding technique, we can compress the string to a smaller size.
Huffman coding first creates a tree using the frequencies of the character and then generates code for each character.
Once the data is encoded, it has to be decoded. Decoding is done using the same tree.
Huffman Coding prevents any ambiguity in the decoding process using the concept of prefix code ie. a code associated with a character should not be present in the prefix of any other code. The tree created above helps in maintaining the property.

<a name="lz77"/>

# LZ77
LZ77 uses the already scanned portion of the message as a dictionary. To achieve compression, he tries to replace the next fragment of the message with a pointer to the contents of the dictionary.

As a data model, LZ77 uses a "sliding" window on the message, divided into two unequal parts. The first, larger in size, includes the already viewed part of the message. The second, much smaller one, is a buffer containing not yet encoded characters from the input stream. The algorithm tries to find a fragment in the dictionary that matches the contents of the buffer.

#### Example
Input string: ``` aabbaaaaaaaaabbaaab ```

Output list: ```[(0, 2, 'a'), (0, 2, 'b'), (4, 2, 'a'), (1, 7, 'a'), (11, 5, 'b'), (4, 1, 'b')]```

<a name="lzw"/>

# LZW
LZW is a lossless data compression algorithm, that is based on the idea of dynamic creation of dictionary (hash table) that would map longer pattern than appear in text to some shorter pattern (number, for instance).

### Short specification
The compression process is as follows. The characters of the input stream are sequentially read and a check is made to see if such a string exists in the created string table. If such a string exists, the next character is read, and if the string does not exist, the code for the previous found string is entered into the stream, the string is entered into the table, and the search begins again.
For example, if byte data (text) is compressed, then there will be 256 rows in the table (from "0" to "255"). If a 10-bit code is used, then the values ​​for the rows remain in the range from 256 to 1023. New rows form the table sequentially, that is, the row index can be read as its code.
The decoding algorithm only needs the encoded text as input, since it can recreate the corresponding lookup table directly from the encoded text. The algorithm generates a uniquely decoded code by adding a new row to the table of strings each time a new code is generated. LZW constantly checks to see if the string is already known and, if so, prints out the existing code without generating a new one. Thus, each line will be stored in a single copy and have its own unique number. Therefore, when decrypting, when a new code is received, a new line is generated, and when an already known one is received, the line is extracted from the dictionary.


<a name="deflate"/>

# Deflate
Deflate is a lossless data compression algorithm, that uses both LZ77 or its derivatives, combined with Huffman coding.

<br/>
In our work, we implemented slightly simplified realisation of deflate algorithm, which though uses the main idea of it. Huffman tree for encoded via LZ77 message is usually created dynamically. Algorithm also supports different modes of encoding (no compression / compressed with dynamic Huffman codes). Fixed Huffman codes table was rejected so to make the memory consumption less (It does not influence the performance that much, though takes some space, which is visible for little chunks of data).

### Short specification:
- The block sizes are arbitrary, except that non-compressible blocks are limited to 65,535 bytes.
- Each block is compressed using a combination of the LZ77 algorithm and Huffman coding.
- The representation used in the "deflate" format limits distances to 32K bytes and lengths to 258 bytes, but does not limit the size of a block, except for uncompressible blocks, which are limited as noted above.

- Each type of value (literals, distances, and lengths) in the compressed data (produced by LZ77 or it derivative) is represented using a Huffman code, using one code tree for literals and lengths and a **separate** code tree for distances.
- The code trees for each block appear in a compact form just before the compressed data for that block
- Data elements are packed into bytes in order of increasing bit number within the byte, i.e., starting with the least-significant bit of the byte.
- Huffman codes are packed starting with the most-significant bit of the code.
- Each block of compressed data begins with 3 header bits containing the following data:
   - first bit       BFINAL (BFINAL is set if and only if this is the last block of the data
         set.)
   - next 2 bits     BTYPE
- BTYPE specifies how the data are compressed, as follows:
   - 00 - no compression
   - 01 - compressed with fixed Huffman codes
   - 10 - compressed with dynamic Huffman codes
   - 11 - reserved (error)

