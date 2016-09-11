# Welcome to the srtpdecrypt wiki!

srtpdecrypt decrypts SRTP Audio streams from .pcap files when given the key material. Audio codecs G.711, G.722, SILK/8000 and SILK/16000 are supported. srtpdecrypt depends on the pcap library to be installed. The following limitations apply:
* Operates only on .pcap files in tcpdump format, .pcapng files are not suppoprted.
* Will decrypt only UDP RTP streams, TCP RTP streams are not supported.
* Will decrypt only RTP streams that are encoded in PCMU, PCMA, G.722, SILK/8000 or SILK/16000.
* The quality of the RTP payload in the pcap file needs to be "good enough". The RTP payload is taken from SRTP "as is", there is no error correction or compensation for lost packets.
* Various complex (and very rare) scenarios are not implemented, like sequence number rollover, rekeying etc.
* Only RTP RFC 1889 version, no padding, no extension, no CSRC is supported.
* The only supported crypto suite is AES_CM_128_HMAC_SHA1_80; this corresponds to an HMAC length of 10 bytes.
* Only an MKI length of 1 byte is supported.





## How to compile
srtpdecrypt can be compiled for Windows and Linux. 

### For Windows:
* Download and install the Developer's Pack for WinPcap from https://www.winpcap.org/devel.htm
* In Visual Studio, create a project and include the .h and the .c files
* Add the WinPcap library path in the Linker settings; add wpcap.lib in the Linker Input dependencies
* Compile


### For Linux:
* Download and install the libpcap-dev (for example 'sudo apt-get install libpcap0.8-dev')
* Copy all .h and .c files to a folder
* gcc aes.c analyze.c base64.c decrypt.c extract.c file.c hex.c srtpdecrypt.c usage-and-help.c -o srtpdecrypt -lpcap





## How to decrypt
To decrypt an SRTP Audio stream run  
`srtpdecrypt decrypt <SSRC> <Key> <input_file>`

Example:  
`srtpdecrypt decrypt 0x4ebd56e3 fCaLYx1IEhD62eKqFIGOk1qykNikYcamkFVkde1b input.pcap`


The input_file is the packet capture file that contains the audio stream. Note the input file has to be in tcpdump pcap format; pcapng format is not supported. 

The Key is the 40 byte string that contains the key material for the Audio stream encryption. Grab this key from a SIP trace or a log file that contains SIP traffic. The key exchange in SIP traffic is defined in RFC4568, example:   AES_CM_128_HMAC_SHA1_80 inline:fCaLYx1IEhD62eKqFIGOk1qykNikYcamkFVkde1b|2^31|1:1.  
Make sure you identify the correct key for the SRTP Audio stream that you want to decrypt. 

The Synchronization source identifier (SSRC) uniquely identifies the source of a stream, see https://en.wikipedia.org/wiki/Real-time_Transport_Protocol. Identify the SSRC of the SRTP Audio stream you want to decrypt in Wireshark or by running  
`srtpdecrypt analyze <input_file>`.  
Specify the SSRC with a preceding 0x in the command line.



srtpdecrypt will create output files depending on the codec used in the Audio stream.

If the codec is G.711 PCMA or G.711 PCMU, srtpdecrypt creates a .wav file that can be played directly.

If the codec is G.722, srtpdecrypt creates a raw file with .g722 extension. You can use ffmpeg to convert this to a wav file:  
`ffmpeg -i raw.g722 out.wav`

If the codec is SILK/8000 or SILK/16000, srtpdecrypt creates a SILK SDK binary file with .bin extension. You can use the SILK SDK decoder tool to convert this to a raw pcm file, which can then be converted to .wav using ffmpeg:  
`decoder.exe output-SILK16000.bit help.pcm -Fs_API 16000`  
`ffmpeg.exe -f s16le -ar 16000 -i help.pcm out.wav`

(Note: executables of the SILK SDK decoder tool for Windows and for Linux are included for convenience. You can also grab the SILK SDK from https://github.com/gaozehua/SILKCodec and compile the decoder tool yourself.)

Codecs other than G.711, G.722 and SILK/8000 or SILK/16000 are not supported.




***



To detect RTP streams in a .pcap file run  
`srtpdecrypt analyze <input_file>`

Example:  
`srtpdecrypt analyze input.pcap`


***

I am interested in feedback. If you have any, please send it to jacquy@posteo.de.
