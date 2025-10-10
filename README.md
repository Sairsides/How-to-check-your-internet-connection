# How-to-check-your-internet-connection
This is guide to check your internet connection

For Windows and Linux you need to open Command Prompt/Terminal. Then paste this command "ping 8.8.8.8"

You will get somethink like this:

Pinging 8.8.8.8 with 32 bytes of data:

Reply from 8.8.8.8: bytes=32 time=18ms TTL=115

Reply from 8.8.8.8: bytes=32 time=13ms TTL=115

Reply from 8.8.8.8: bytes=32 time=18ms TTL=115

Reply from 8.8.8.8: bytes=32 time=11ms TTL=115

#Time shows how fast is your connection

Ping statistics for 8.8.8.8:

  Packets: Sent = 4, Received = 4, Lost = 0 (0% loss), 
  
  #Sent shows how many packets you send and Received shows how many of them you got back
    
Approximate round trip times in milli-seconds:

  Minimum = 11ms, Maximum = 18ms, Average = 15ms 
  
  #Shows how fast is your connection

If you get "Request timed out." it means that the packets that you send, they got lost in other words your connection is very bad.
