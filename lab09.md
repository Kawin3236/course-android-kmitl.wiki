SQLite
Room ก็เป็นSQLiteแต่มีแพทเทิลมาให้
   -Room Database 
    -Data Access Object เป็นตัวเก็บว่าจะทำอะไรกับตัวData, Entityบ้าง
Start Lab:
เพิ่มลงในGradle

Gradle:project
   allprojects {
     repositories {
       jcenter()
       maven { url 'https://maven.google.com' }
     }
   }

Gradle:app
implementation "android.arch.persistence.room:runtime:1.0.0-rc1"
annotationProcessor "android.arch.persistence.room:compiler:1.0.0-rc1"