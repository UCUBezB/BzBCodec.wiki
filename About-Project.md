# [Codeyc Basics](https://www.streamingmedia.com/Articles/ReadArticle.aspx?ArticleID=74487)
Codecs are compression technologies and have two components, an encoder to compress the files, and a decoder to decompress. There are codecs for data (PеKZIP), still images (JPEG, GIF, PNG), audio (MP3, AAC) and video (Cinepak, MPEG-2, H.264, VP8).
There are two kinds of codecs; lossless, and lossy. Lossless codecs, like PKZIP or PNG, reproduce the same exact file as the original upon decompression.

## BzBCodec
BzBCodec -- project-codec which provides an opportunity to convert images (.jpg, .png), videos (.mp4, .mov) and audio (.mp3) to files with .bvbi (for images), .bzbv (for videos), .bzba (for audio files). 
## Converter
Converter is implemented by using lz77 algorithm as default algorithm for compression.\
Implementation of converter allows specifying algorithm for compression among implemented:
- Huffman
- LZ77 (algorithm is default algorithm for compressing of the codec and there are many reasons for that):
    * Custom implementation of the algorithm to ensure its usability in our case
    * Algo is written by using numpy arrays
    * Algorithm is optimised to ensure its speed
- LZW
- Deflate

Converter allows compressing your image, video or audio file and saving them in a lossless way in our bzb format.
## Player
BzBCodec-project contains a player for images, videos, audios in file with our extensions which works asynchronously (decompress and play files simultaneously).
