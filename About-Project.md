# [Codeyc Basics](https://www.streamingmedia.com/Articles/ReadArticle.aspx?ArticleID=74487)
Codecs are compression technologies and have two components, an encoder to compress the files, and a decoder to decompress. There are codecs for data (PеKZIP), still images (JPEG, GIF, PNG), audio (MP3, AAC) and video (Cinepak, MPEG-2, H.264, VP8).
There are two kinds of codecs; lossless, and lossy. Lossless codecs, like PKZIP or PNG, reproduce the same exact file as the original upon decompression.

## BzBCodec
BzBCodec -- project-codec which provides an opportunity to convert images (.jpg, .png), videos (.mp4, .mov) and audio (.mp3) to files with .bvbi (for images), .bzbv (for videos), .bzba (for audio files). 
## Converter
Converter is implemented using 4 different compression algorithms:
- Huffman
- LZ77 (written by using numpy arrays which allows us to compress/decompress audio and videos pretty fast.)
- LZW
- Deflate
## Player
BzBCodec-project contains a player for images, videos, audios in file with our extensions which works asynchronously (decompress and play files simultaneously).
