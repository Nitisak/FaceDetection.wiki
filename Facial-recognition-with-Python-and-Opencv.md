สวัสดีครับ พอดีช่วงนี้ผมลาหยุดยาวปีใหม่ ประกอบกับที่บ้านซึ่งเป็นร้านค้า ของหายบ่อยเลยว่าจะลองหาวิธีทำ facial recognition เพื่อจะเอาไปใช้ในการ ดูภาพกล้องวงจรปิด และพัฒนาเพิ่มเติมต่อไป

พอดีไปเจอบทความเก่าซึ่งน่าสนใจเลยอยาก เอามาลองเขียนเผื่อ เพื่อนๆ พี่ๆ น้องๆ คนไหนมีอะไรแนะนำก็แตก Branch แล้ว commit มาได้เลยครับ ถ้าเห็นมีประโยชน์เดี่ยว merge ให้ 

App นี้ผมจะลองใช้ Python 2.7 กับ OpenCV2.4.13 ซึ่งจะลงรายละเอียดถัดไป

สิ่งที่เราจะต้องทำก่อนจะเขียนโปรแกรม ก็คือการติดตั้ง ลองดูวิธีจาก ลิงค์นี้นะครับ <Add Link >

## หลังจากนั้นเรา รู้จักกับ OpenCV กันก่อนดีกว่าครับ
OpenCV (Open Source Computer Vision Library: http://opencv.org) คือ Open Source ที่ได้รับความนิยมอย่างมาก ที่ใช้ในการพัฒนาเป็น application เกี่ยวกับการประมวลผลรูปภาพจากคอมพิวเตอร์ สามารถใช้ได้กับ C++, C, Python and Java interfaces และ supports Windows, Linux, Mac OS, iOS รวมถึง Android.

## OpenCV ที่เราเอามาใช้ มันทำงานยังไงนะ ?
OpenCV ใช้ machine learning algorithms เพื่อ search หน้าคนในแต่ละรูป โดยขั้นแรก จะแบ่งรูปของเราให้เป็นส่วนเล็กๆ หลายๆส่วน พอเพื่อจะทำให้ง่ายต่อการวิเคราะห์ว่าตรงนี้เป็นหน้าคนหรือป่าว ส่วนเล็กๆ ที่ว่านี้เราเรียกว่า classifiers ในรูปหนึ่งรูปบางที เราอาจจะมี classifiers หลายพันหรือเป็นหมื่นก็ได้ 

ส่วนที่จะถูกตัดสินว่าเป็นรูปหน้าคนต้องตรงกับเงื่อนไขทุกประการ จะเริ่มต้องทำให้ครบทุก block โดยริ่มจากมุมบนด้านซ้าย ไล่ลงมาเรื่อย ซึ่งการวิเคราะห์ว่า block เป็นหน้าคนหรือไม่นั้น จะต้องใช้การคำนวนยอะมาก อาจจะทำให้ computer เราค้างไปได้

เพื่อป้องกันปัณหานี้ OpenCV เลยใช้การทำงานที่เรียกว่า cascades ก็คือการแบ่งการตรวจสอบรูปให้เป็นหลายขั้นตอน ตามความละเอียดในการตรวจสอบ โดยขั้นแรกจะเริ่มจากตรวจคร่าวๆ ถ้าผ่านค่อยไปตรวจละเอียดมากขึ้น เรื่อยๆ จนครบ 

ฟังดูอาจจะดูยากแต่จริงๆ แล้ว OpenCV มี ข้อมูลซึ่งเก็บอยู่ใน XML file มาให้เพื่อลดขั้นตอนตรงนี้นิดนึง ส่วนการจะสร้างไฟล์ข้อมูลนี้ขึ้นมาได้ยังไง ขอติดไว้ก่อนนะครับ 

มาเริ่ม เขียน Code เลยดีครับ 
ตัว code จริงๆ จะอยู่ใน file ชื่อว่า "Face_Detection.py" และ haarcascade_frontalface_default.xml ที่ทาง OpenCV ให้มาโดย clone ได้จาก [Repo](https://github.com/Nitisak/FaceDetection.git) นี้ได้เลยครับ 

เริ่มจากการ Import libs มาใน Program เราก่อน โปรแกรมนี้เราต้องการ 2 Libs คือ cv2 คือ OpenCV และ sys จะรับ parameters จาก command line 

`import cv2`

`import sys`

Program เราจะรับ Parameters เข้ามา 2 ตัวคือ รูปที่เรากำลังจะหา และ CaseCade data file.

# Get user supplied values

`imagePath = sys.argv[1]`

`cascPath = sys.argv[2]`

โหลด Cascade XML file เข้าสู่ Memory เพื่อจะทำไปใช้ต่อไป

# Create the haar cascade
`faceCascade = cv2.CascadeClassifier(cascPath)`

อ่านรูปที่เราต้องการหา แล้วทำให้มันอยู่ในรูปแบบ grayscale.

# Read the image
`image = cv2.imread(imagePath)`
`gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)`


Credit :
https://realpython.com/blog/python/face-recognition-with-python/ 