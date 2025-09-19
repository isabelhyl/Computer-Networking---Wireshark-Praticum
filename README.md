[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/tPVgLsdF)
| Name                   | NRP        | Class |
|------------------------|------------|-------|
| Isabel Hayaaulia Ismail | 5025241082 | IUP   |


## Task 1

- Flag

  `JARKOM25{Ja0G_Bbbb4ng3t_S1_RWX2P0LWKEDA65IC6EZKI0APQW3J0D0xl0vel1gvwwx3tvwq7aivy8a6x7bb6_cd64bcfde3f60ac3f20f7736fbb0e820}`

> a. Berapa banyak packet yang terekam pada file pcapng?

> _a. How many packets are recorded in the pcapng file?_

**Answer:** `9596`

- Filter expression

  `-`

- Explanation

  `Solution:
--> go to "Capture File Properties"
--> look at the amount of packets captured`

- Output result

  <img width="1919" height="997" alt="WIRESHARK 1 1" src="https://github.com/user-attachments/assets/b30f9ab7-da9d-4984-842f-1ae3a32e747d" />


<br>
<br>

> b. Ada berapa jenis protocol (total) yang terekam pada traffic?

> _b. How many types of protocol (totals) are recorded in the traffic?_

**Answer:** `12`

- Filter expression

  `-`

- Explanation

  `--> go to Statistics 
--> go to "Protocol Hierarchy Statistics"
--> count the amount of rows inside of Protocol`

- Output result

  <img width="1919" height="1014" alt="WIRESHARK 1 2" src="https://github.com/user-attachments/assets/ad6d3684-ef74-45de-8df0-bae0d6e437c1" />


<br>
<br>

> c. Ada berapa jenis protocol berbasis TCP yang terekam pada traffic?

> _c. How many types of TCP-based applications protocol are recorded in the traffic?_

**Answer:** `8`

- Filter expression

  `-`

- Explanation

  `--> go to Statistics 
--> go to "Protocol Hierarchy Statistics"
--> go to the "Transmission Control Protocol" row
--> count the child rows inside of "Transmission Control Protocol"
`

- Output result

  <img width="1919" height="912" alt="WIRESHARK 1 3" src="https://github.com/user-attachments/assets/1a1f77ef-7960-4eb7-9394-220e668cd381" />


  <br>
  <br>

> d. Ada berapa banyak packet dengan protokol TCP murni yang terekam pada traffic (tanpa data)?

> _d. How many packets with pure TCP protocol are recorded in the traffic (without data)?_

**Answer:** `3223`

- Filter expression

  `-`

- Explanation

  `--> search "tcp" in the display filter
--> go to the "Transmission Control Protocol"
--> look at the "End Packets" column`

- Output result

  <img width="1919" height="1015" alt="WIRESHARK 1 4" src="https://github.com/user-attachments/assets/04914919-fda4-4b16-ab42-b223c4c886cc" />


## Task 2

- Flag

  `JARKOM25{N1c3_0ne_b4nggg_LSBAFPGDOQyuMM13yhybrbxvvyorbiwgdrcswc3r4t0ps33125775376802907582_c835b5715808057c56cf0bb2919e3454}`

> a. Berapa banyak packet berhasil yang berbasis murni TCP dan memiliki flag [ACK]?

> _a. How many packets succeed that are pure TCP based and have [ACK] flag?_

**Answer:** `3209`

- Filter expression

  `tcp && tcp.flags.ack==1`

- Explanation

  Solution:
--> display filter: tcp && tcp.flags.ack==1
--> go to "Statistics"
--> go to "Protocol Hierarchy Statistics"
--> go to "Transmission Control Protocol"
--> go to "End Packets"

Answer: 
in the "End Packets" column, it shows 3211, but since there are 2 packets that have failed to be captured, the answer should be substracted by 2, which means that there are a total of 3209 pure tcp packets that have ACK flags.

- Output result

  <img width="1906" height="966" alt="WIRESHARK 2 1" src="https://github.com/user-attachments/assets/425a033c-8099-41e2-97d3-ceb1b7b0e035" />


  <br>
  <br>

> b. Berapa banyak packet berhasil yang berbasis murni TCP yang hanya memiliki flag [ACK]?

> _b. How many packets succeed that are pure TCP based and have only [ACK] flag?_

**Answer:** `3172`

- Filter expression

  `tcp && tcp.flags.ack == 0x10 `

- Explanation

  Solution:
--> display filter: tcp && tcp.flags.ack == 0x10 
(each flag is just one bit in the tcp.flags field, and the ACK flag is represented with the hex value 0x10)
--> go to "Statistics"
--> go to "Protocol Hierarchy Statistics"
--> go to "Transmission Control Protocol"
--> go to "End Packets"

Answer: 
in the "End Packets" column, it shows 3174, but since there are 2 packets that have failed to be captured, the answer should be substracted by 2, which means that there are a total of 3172 pure tcp packets that have ACK flags.

- Output result

<img width="1919" height="990" alt="WIRESHARK 2 2" src="https://github.com/user-attachments/assets/9e8eb7f2-5dbe-4fb6-829f-eee063838317" />


  <br>
  <br>




> c. Berapa banyak packet berhasil yang berbasis murni TCP dan memiliki flag selain hanya [ACK]?

> _c. How many packets succeed that are pure TCP based and contain flags other than just [ACK] flag?_

**Answer:** `49`

- Filter expression

  `-`

- Explanation

  Solution: 
All pure TCP: 3223
TCP and only contain ACK flag: 3172

3223 - 3172 = 51
51 - 2 = 49

Answer: 49 (but in my opinion the answer should be 51)

- Output result

  <img width="1916" height="1016" alt="WIRESHARK 2 3" src="https://github.com/user-attachments/assets/224f78b0-e941-4d82-8297-179aecd19079" />


  <br>
  <br>

## Task 3

- Flag

  `JARKOM25{W0w_Y0uU_h4V33e_d0n3_444_90od_j0bB_J2DJOg0dl1k3un5z25s5zhvvwandpaoqwg_8cbe9b028d9ce8a43f5e5e6ef92897da}`

> a. Pada port berapa client telnet terbuka?

> _a. In what port is the telnet client open?_

**Answer:** `54184`

- Filter expression

  `telnet`

- Explanation

  - Telnet client --> a computer/software that starts a telnet connection (basically telnet itself is the server, which listens and responds)
- by default, Telnet servers listen in on port 23
- we have to find the port of the client that's communicating with port 23

in order to do that:
--> display filter: "telnet"
--> click on one of the network data
--> go to the packet details pane, and go to Transmission Control Protocol 
--> look at source and destination port. if the source is 23 (server-client communication), then the client should be the destination port, and vice versa (client-server communication). The port that should appear is port 54184

- Output result

  <img width="1919" height="1012" alt="WIRESHARK 3 1" src="https://github.com/user-attachments/assets/75e140f0-8ecb-400b-89b8-6978ca7d7b9d" />


  <br>
  <br>

> b. Berapa byte file response yang dikirim dari server?

> _b. How many bytes of the response files are sent from the server?_

**Answer:** `1449`

- Filter expression

  `telnet`

- Explanation

  
port 23 = IP 172.16.16.102 (server)
port 54184 = 172.16.16.101 (client)

therefore, we have to search for ports that are sent from the source IP of 172.16.16.102

--> select one of the ports that contain the source IP of 172.16.16.102
--> right click on it, click "Apply as filter" >> "Selected"
--> go to Statistics >> Protocol Hierarchy Statistics >> Telnet >> Bytes

- Output result

<img width="1909" height="1003" alt="WIRESHARK 3 2" src="https://github.com/user-attachments/assets/91117828-0f81-4552-87ba-7b3d28a83862" />


  <br>
  <br>

> c. Apa username yang digunakan client telnet untuk berhubungan dengan server?

> _c. What telnet client's username is used to connect with the server?_

**Answer:** `jovyan`

- Filter expression

  `telnet`

- Explanation

  Solution: 
- click on one of the IP addresses of the client
- follow TCP stream
- scroll down till you find the username

- Output result

  <img width="1919" height="1018" alt="WIRESHARK 3 C AND D" src="https://github.com/user-attachments/assets/cb6cd343-e7d1-4f2b-87e1-8dcb9a66d395" />


  <br>
  <br>

> d. Apa password client telnet?

> _d. What is the telnet client's password?_

**Answer:** `123`

- Filter expression

  `telnet`

- Explanation

  Solution:
- click on one of the IP addresses of the client
- follow TCP stream
- scroll down till you find the password

- Output result

  
<img width="1919" height="1018" alt="WIRESHARK 3 C AND D" src="https://github.com/user-attachments/assets/f867c696-a49b-445f-a339-cb8aa2c60578" />

  <br>
  <br>

## Task 4

- Flag

  `JARKOM25{G04t__a4n4liz333er_BQOKJJP31TIS7OIS9NTRfr0gbxuttxol8va9v1pr3ys9400871261_882f80b276656633c086addbd2d48ad7}`

> a. Apa perintah pertama yang ditulis client pada koneksi telnet?

> _a. What is the first command that client wrote on telnet connection?_

**Answer:** `echo`

- Filter expression

  `telnet`

- Explanation

  `search in the tcp stream file`

- Output result

  <img width="1919" height="1014" alt="WIRESHARK 4 1" src="https://github.com/user-attachments/assets/52b9007a-890b-42c7-8eee-26ac15938a69" />


  <br>
  <br>

> b. Apa nama file .txt di server (ditulis bersama ekstensinya)?

> _b. What is the name of .txt file on the server (write with the extension)?_

**Answer:** `test.txt`

- Filter expression

  `telnet`

- Explanation

  `search in the tcp stream file`

- Output result

  <img width="1860" height="854" alt="WIRESHARK 4 2" src="https://github.com/user-attachments/assets/bcd555ea-d886-40f8-9fbb-15116d427a6d" />

  <br>
  <br>

> c. Apa kata pertama dari frasa yang dimasukkan client ke dalam file sebelumnya?

> _c. What is the first word that the client inserted into the previous file?_

**Answer:** `Jarkom`

- Filter expression

  `telnet`

- Explanation

  `search in the tcp stream file`

- Output result

  <img width="1876" height="829" alt="WIRESHARK 4 3" src="https://github.com/user-attachments/assets/9783faff-97e9-4238-8fa9-9d258cc62aa9" />

  <br>
  <br>

## Task 5

- Flag

  `JARKOM25{n4il0ng_m1lk_dr4g000n_88M028IBZZFVMMD3USKGII97Z0L0B0cr0cp0neyiswxpi0t1r6veg6b439_599923f440cc5ed0df53ccd32a767afa}`

> a. Berapa banyak packet berbasis HTTP yang terekam pada file pcapng?

> _a. How many HTTP packets are recorded in the pcapng file?_

**Answer:** `298`

- Filter expression

  `http`

- Explanation

  --> display filter: http
--> go to Protocol Hierarchy Statistics >> Hypertext Transfer Protocol >> Packets

- Output result

  <img width="1919" height="912" alt="WIRESHARK 5 1" src="https://github.com/user-attachments/assets/384e591d-b9ca-4187-8d7c-d1decbd6a21b" />

  <br>
  <br>

> b. Ada berapa HTTP packet yang berupa response?

> _b. How many response HTTP packets are recorded in the traffic?_

**Answer:** `149`

- Filter expression

  `http.response`

- Explanation

  --> display filter: http.response
--> go to Protocol Hierarchy Statistics >> Hypertext Transfer Protocol >> Packets

- Output result

  <img width="1275" height="929" alt="WIRESHARK 5 2" src="https://github.com/user-attachments/assets/f3c07c24-e127-4f2a-91f9-35acc0a62666" />


  <br>
  <br>

> c. Ada berapa paket berbasis HTTP yang berhasil?

> _c. How many HTTP packets that succeed?_

**Answer:** `296`

- Filter expression

  `http.response.code==200`

- Explanation

  --> display filter: http.response.code==200
--> go to Protocol Hierarchy Statistics >> Hypertext Transfer Protocol >> Packets

Answer: 
In the Packets column, it says 148 packets, but since we're counting not just the response but also the request packets, we have to multiply this number by 2. Therefore, the answer is 296.

- Output result

  <img width="1649" height="832" alt="WIRESHARK 5 3" src="https://github.com/user-attachments/assets/46fa6019-3617-4ce8-a5da-7ec1fa98e638" />

  <br>
  <br>

> d. Apa alamat IP dari client HTTP yang tersambung lokal dengan mesin lain?

> _d. What is the client HTTP IP Address in connection with other local machine?_

**Answer:** `172.16.16.101`

- Filter expression

  `http`

- Explanation

  `scroll through the network columns`

- Output result

  <img width="1919" height="1018" alt="CHALLENGE 5 4" src="https://github.com/user-attachments/assets/56c07387-ff7b-490a-a220-b55d58815d17" />


  <br>
  <br>

## Task 6

- Flag

  `JARKOM25{br0mb44rdin0u_Cr0ccc0c0c0cdi1l10l_1995903385awaesaeb9sutyof1sh1n0buQ0MG55E1Y3MLZTI_61e99b67a61070c5992e014def84d8a3}`

> a. Apakah kamu menemukan fake flag? Tuliskan seluruhnya!

> _a. Did you find the fake flag? Write it whole!_

**Answer:** `FakeFlag{JarkomGampang}`

- Filter expression

  `http`

- Explanation

  Solution:
filter: http
display filter: string, "FAKE"
--> follow http stream

- Output result

  <img width="979" height="968" alt="WIRESHARK 6 1" src="https://github.com/user-attachments/assets/d4cdcf26-4960-4bdb-b19f-89124339f44d" />


  <br>
  <br>

> b. Tuliskan username dan password yang tertulis! (format username:password)

> _b. Write the written username and password! (format username:password)_

**Answer:** `Rey:123`

- Filter expression

  `http.request.uri contains "passwd.txt"`

- Explanation

 filter: http.request.uri contains "passwd.txt"
--> follow http stream

- Output result

 <img width="1048" height="861" alt="WIRESHARK 6 2" src="https://github.com/user-attachments/assets/9555ec2f-8a12-46e6-bad4-5c96288e584c" />


  <br>
  <br>

## Task 7

- Flag

  `JARKOM25{tr4l4lel0_tr1lil1_ytl9177t6ak3b0s0sE5AG5CVW89M04B4_7dcba665a59ab353d2e2a4591e609c15}`

> Apa nama gambar yang direquest oleh client? (tulis dengan ekstensinya)

> _What is the image that is being requested by the client? (write with its extension)_

**Answer:** `donalbebek.jpg`

- Filter expression

  `http`

- Explanation

  Solution: display filter "http" and search for string packets that contain image extensions such as .png, .jpg, .jpeg, etc, and try to input all the images you can find until you get the right answer.

- Output result
<img width="1919" height="1018" alt="WIRESHARK 7" src="https://github.com/user-attachments/assets/672e64ec-eb6a-4330-89c2-7e2f372c0779" />

  

  <br>
  <br>

## Task 8

- Flag

  `JARKOM25{y0u_4r3_s0_G00d_1n_F0r3nsic_6TEKBV65UPN5T5I9GUGD6C2LY8VB3Gx45y4n6a40h96be1uu31set0dcwaa6_c3b43990703cf46c1d0aea0d19225ba6}`

> a. Berapa banyak packet berbasis FTP yang terekam pada file pcapng? (with the data)

> _a. How many FTP packets are recorded in the pcapng file? (with the data)_

**Answer:** `81`

- Filter expression

  `ftp || ftp-data `

- Explanation

 filter: ftp || ftp-data 
--> go to statistics >> capture file properties >> displayed

- Output result

  <img width="957" height="977" alt="WIRESHARK 8 1" src="https://github.com/user-attachments/assets/003a2ef9-8859-4401-aca0-f55775602bca" />


  <br>
  <br>

> b. Apa username dan password client di koneksi FTP? (tulis dalam format username:password)

> _b. What is the client's username and password in FTP connection? (write in following format username:password)_

**Answer:** `rey:password123lingangu`

- Filter expression

  `ftp || ftp-data `

- Explanation

  filter: same as before >> look at the info column

- Output result
<img width="1168" height="760" alt="WIRESHARK 8 2" src="https://github.com/user-attachments/assets/72ff44cb-87aa-4b8d-8801-ae9423e09550" />

  <br>
  <br>

> c. What is the client's command for showing server directory that was sent on request packet?

> _c. Apa command client untuk melihat direktori server yang dikirimkan dalam request packet?_

**Answer:** `LIST`

- Filter expression

  `ftp || ftp-data `

- Explanation

 Solution: use the previous display filter and look at the info column

- Output result

  
<img width="1201" height="932" alt="WIRESHARK 8 3" src="https://github.com/user-attachments/assets/0131fb7a-2cac-486a-9ef5-bb4c070d5547" />

  <br>
  <br>

## Task 9

- Flag

  `JARKOM25{j4rk000000mmm_g4mpp4444n9999999_04511688138i41L4h5ez88wh2pa321k0ncol4NZS88DJ6ED3HQ4_aec8e0d958060e772636bbd454008c96}`

> a. Apa alamat IP dari FTP server?

> _a. What is the FTP server IP Address?_

**Answer:** `172.16.16.101`

- Filter expression

  `ftp || ftp-data`

- Explanation

  Solution:
There are 2 main IP addresses, which are:
- 172.16.16.102 >> mainly sends requests
and
- 172.16.16.101 >> mainly sends responses
A client sends requests, and a server responds to those requests. 
Therefore, the answer is: 172.16.16.101

- Output result

  <img width="1025" height="942" alt="WIRESHARK 9" src="https://github.com/user-attachments/assets/41adcc8e-2876-4df2-baef-9e8e040375bd" />


  <br>
  <br>

> b. Berapa banyak file yang ada dalam direktori FTP server?

> _b. How many files are there inside the FTP server directory?_

**Answer:** `7`

- Filter expression

  `ftp || ftp-data`

- Explanation

  - display filter ftp || ftp-data
- search string "LIST" >> follow tcp stream >> 7 files are listed

- Output result

  <img width="1916" height="936" alt="WIRESHARK 9B" src="https://github.com/user-attachments/assets/09bdb02f-8d2b-49f0-84c7-38a8fea1b5a1" />



  <br>
  <br>

> c. Apa nama dari file yang digunakan dalam page.html? (tulis lengkap namanya beserta ekstensinya dan dipisahkan dengan koma ',')

> _c. What are the filenames used in the page.html? (write the filebames with their extensions and separate them with comma ',')_

**Answer:** `pokijan.jpg,research_center.jpg`

- Filter expression

  `ftp-data`

- Explanation

  `click on the info column with "page.html" >> follow tcp stream`

- Output result
<img width="1905" height="983" alt="Screenshot 2025-09-15 004256" src="https://github.com/user-attachments/assets/7a53b612-b7ed-48cc-843a-94a4b122a337" />

  

  <br>
  <br>

## Task 10

- Flag

  `JARKOM25{f1nisssshs55s5s533s_l1n333ee333E3_712640399329104k1nprrkjh34521512312310K5QSC2BHX48K1_4e2e90ee4113a67437b9edd51d53a62b}`

> a. Apa nama file yang mengandung string terencode?

> _a. What is the filename that contains encoded string?_

**Answer:** `secret.txt`

- Filter expression

  `ftp-data`

- Explanation

  `search for a string "txt", and search through each file to see if there are any encryptions in the tcp stream`

- Output result

  <img width="1917" height="947" alt="WIRESHARK 10 1" src="https://github.com/user-attachments/assets/4104df65-a477-4359-baea-2a0ac54832a1" />


  <br>
  <br>

> b. Apa nama file hasil copy file sebelumnya?

> _b. What is the filename of the previous file copy?_

**Answer:** `secret1.txt`

- Filter expression

  `ftp-data`

- Explanation

  `filter ftp-data, go to the secret.txt tcp stream, and secret1.txt is in STOR`

- Output result

  <img width="1464" height="828" alt="WIRESHARK 10 B" src="https://github.com/user-attachments/assets/73326229-4a83-44d3-a636-d839351e656f" />


  <br>
  <br>

> c. What is the decoded string from the previous file?

> _c. Apa decoded string dari file tersebut?_

**Answer:** `Pada suatu hari Rey bertemu dengan Nailong the Milk Dragon. Ketika bertemu, Rey mengajarkan Nailong apa itu Jaringan Komputer. Nailong pun senang karena ternyata Jaringan Komputer itu gampang.`

- Filter expression

  `-`

- Explanation

  `decode from base64 to string`

- Output result
<img width="1233" height="787" alt="WIRESHARK 10 LAST" src="https://github.com/user-attachments/assets/ecbb5215-16bf-4430-84e4-c342f7e37e9f" />

  

  <br>
  <br>

## Summary

In this practicum, I learned about the functionalities of Wireshark, how it works, and the many different features.

## Problems

Not enough time to write the practicum report due to many crashing deadlines (it's a personal problem though).

