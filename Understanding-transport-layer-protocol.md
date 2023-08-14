**1. Open the pcap file “tcp” in Wireshark to answer the following questions.**

a. What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu?

![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/f9d60dc9-9a19-489c-b406-36e2f170ec7b)

b. What is the IP address of gaia.cs.umass.edu? On what port number is it sending and receiving TCP segments for this connection?

![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/e959c703-1991-40a9-acf9-44cb6d7c64c2)

c. What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What is it in the segment that identifies the segment as a SYN segment?

![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/2c6874fe-5c97-41a6-9a49-0323ea362c61)

d. What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment?

![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/bf4e1ae0-36aa-42f5-8d6a-a4738ed27494)

e. What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field.

![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/2867f411-bdf0-4dc3-b663-c6fd509f0325)

f. Plot the RTT graph using Wireshark.
![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/593e0da0-98da-491c-aa79-cb939e445bed)

g. What is the length of each of the first six TCP segments (HTTP POST)?

![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/42e4e3b8-7b9f-460f-a0a0-4a2a0adc77da)
![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/f31a0d10-bd3b-4d8c-b2ce-4278764f6ae3)


