# เทียบ Test Case ของฉันกับของ AI
TC,weight_kg,distance_km,member,expected_baht,technique
TC01,0.5,30,none,50,EP
TC02,3,120,VIP,127.5,EP
TC03,7,300,normal,285,EP
TC04,15,600,none,550,EP
TC05,0.05,30,none,REJECT,EP
TC06,21,30,none,REJECT,EP
TC07,0.5,30,VIP,42.5,EP
TC08,0.5,30,normal,47.5,EP
TC09,0.1,1,none,50,BVA
TC10,1.0,50,none,50,BVA
TC11,1.1,51,VIP,127.5,BVA
TC12,20.0,500,none,450,BVA

ค่าระยะทางเพิ่ม    ค่าฝั่งล่าง(กม.)   ค่าฝั่งบน(กม.)      ค่าจัดส่ง         ประเภท
1                  0                >=1            -            Invalid  
2                  1                0            ไม่คิดเพิ่ม        Valid
3                  51               200          50 บาท         Valid
4                  201              500          100 บาท        Valid
5                  >=500              -          200 บาท        Valid


ค่าจัดส่งตามน้ำหนัก    ค่าฝั่งล่าง(กก.)       ค่าฝั่งบน(กก.)      ค่าจัดส่ง         ประเภท
1                      0.0                >=0.1            -           Invalid  
2                      0.1                1.0           50 บาท         Valid
3                      1.1                5.0           100 บาท        Valid
4                      5.1                500           200 บาท        Valid
5                      10.1               20.0          350 บาท        Valid
5                      >=20.0                 -             -          Invalid

BVA
ลำดับ 	ค่าทดสอบ(กก.)		ประเภทที่คาดหวัง		ผลลัพธ์ที่คาดหวัง
1	        0.1	  	            Valid		        50 บาท
2	        1.0		            Valid		        50 บาท
3	        1.1		            Valid		        100 บาท
4	        5.0		            Valid		        100 บาท
5	        5.1		            Valid		        200 บาท
6	        10.0		        Valid		        200 บาท
7	        10.1		        Valid		        350 บาท
8	        20.0		        Valid		        350 บาท
9	        0.0		            Invalid	            ไม่รับจัดส่ง	
10	        20.1		        Invalid	            ไม่รับจัดส่ง