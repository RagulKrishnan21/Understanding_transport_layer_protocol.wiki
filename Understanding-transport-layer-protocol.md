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

h. Are there any retransmitted segments in the trace file? What did you check for (in the trace) in order to answer this question?

There is no re-transmitted packet in the file as no packets were displayed where "tcp.analysis.retransmission" and "tcp.analysis.fast_retransmission" filter was used.
![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/aa2cd309-3672-44b3-b8e2-f8fe54f075a6)
![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/66046fbc-30a8-461c-9d74-fcabc41f2089)

There is no retransmission of packets. This can be concluded by observing the graph which is increasing monotonically.
![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/100d53ef-d9c9-4335-8109-14bd23e51227)

i. What is the throughput (bytes transferred per unit time) for the TCP connection? Explain how you calculated this value.

Throughput is the Calculation of successful data transferred from source to destination within the time period. Higher Throughput means reliable fast data transfer, to calculate the Throughput in wireshark, Take the First ACK Packet (1 Byte No.4 Segment) and Last ACK Packet (164091 Bytes No.203 Segment), Find Difference Between Them Total Data = 164091 - 1 = 164090. Total Transmission time can be calculated by the Difference of Time in First ACK Segment (0.026477 seconds in No.4 Segment) and the Time in Last ACK Segment (5.455830 seconds in No.203 Segment), Therefore Total time is 5.455830 - 0.026477 = 5.4294. Therefore, Throughput of this TCP Connection = Total Data Transmitted / Total Time.

      Throughput = 164090 / 5.4294 = 30222 Bytes/Sec.


***




### **UDP**

2. Open the pcap file “udp” in Wireshark to answer the following questions

j. Select one UDP packet from your trace. From this packet, determine how many fields the are in the UDP header. Name these fields.
![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/ac310728-5410-476d-8517-3f72d552a546)

k. By consulting the displayed information in Wireshark’s packet content field for this packet, determine the length (in bytes) of each of the UDP header fields.
![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/ecccb248-b57c-44db-8c2d-8f6dc12dc25b)

l. The value in the Length field is the length of what? Verify your claim with your captured UDP packet.

![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/355eaf36-de17-4a32-8d2c-11164e3c4b6d)

m. What is the protocol number for UDP? Give your answer in both hexadecimal and decimal notation.
![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/d2321cb5-1612-4aa9-8e87-f2e690278fc8)

n. Examine a pair of UDP packets in which your host sends the first UDP packet and the second UDP packet is a reply to this first UDP packet. (Hint: for a second packet to be sent in response to a first packet, the sender of the first packet should be the destination of the second packet). Describe the relationship between the port numbers in the two packets.?

The source port of the UDP packet sent by the host is the same as the destination port of the reply packet, and conversely the destination port of the UDP packet sent by the host is the same as the source port of the reply packet.
![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/a07dbd83-7b99-4c0f-8ac3-63e986ef0fa4)
![image](https://github.com/RagulKrishnan21/Understanding_transport_layer_protocol/assets/140303514/92447543-9135-4503-868a-f60e4e99c935)


