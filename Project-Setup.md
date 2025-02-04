* "Package Manager" ekranından "Cinemachine" 2.10.3 versiyonlu paketini ekliyoruz. 
* "Timeline" 1.6.5 versiyonlu paketini ekliyoruz.
* "TextMeshPro" 3.0.6 versiyonlu paketini ekliyoruz.
* Tutorial oluşturanın kullanım için hazırladığı "starterassets" dosyasını indiriyoruz. "Assets -> Import Package -> Customo Package" ile indirdiğimiz dosyaları bu sahneye yüklüyoruz.
* "Edit -> Project Settings -> Quality" ayarlarından "Low" dışındaki tüm ayarları siliyoruz. "Anti Aliasing" ayarını "Disabled" olarak güncelliyoruz. "Graphics" sekmesinden "Camera Settings" ayarını açıp, "Transparency Sort Mode: Custom Axis" "Transparency Sort Axis-> X:0 Y:1 Z:0"
* "File -> Save As.." ile proje içerisindeki "Scenes" klasörünü seçip "PersistentScene" olarak sahnemizi kaydediyoruz.
* "Hierarchy" panelinde sağ tık menüden "Cinemachine -> Virtual Camera" ile sanal bir kamera oluşturuyoruz. ismini "PlayerFollowVirtualCamera" olarak güncelliyoruz. Sanal kameranın "Lens -> Orthographic Size" değerini "8.4375" olarak değiştiriyoruz. 
"Body" ayarını "Framing Transposer" olarak güncelleyip aşağıdaki ayarları yapıyoruz.
   > X Damping: 0.7
   > Y Damping: 0.7
   > Z Damping: 0.7
   > Dead Zone Width: 0.1
   > Dead Zone Height: 0.1
* "Hierarchy" deki "Main Camera" yı seçip arkaplan rengini siyah olarak güncelliyoruz. Yeni bileşen olarak "Pixel Perfect Camera" yı ekliyoruz ve aşağıdaki ayarları yapıyoruz.
   > Assets Pixels Per Unity: 16
   > Reference Resolution X: 480, Y: 270
   > Crop Frame X: checked, Y: checked,
   > Stretch fill checked
* Import ettiğimiz paketi manuel olarak nasıl değiştirebiliriz ona bakıyoruz. "Hierarchy" paneline "Create Empty Object" ile "Tree" isminde bir obje oluşturuyoruz.Bu objenin de altına aşağıdaki gibi objeler oluşturuyoruz.
   > Tree
       - TreeSprite (Add Animator & Sprite Renderer)
          - Top (Add Sprite Renderer)
          - Trunk (Add Sprite Renderer)
"TreeSprite" objesinin "Animator" bileşeninin "Controller" değeri üzerine "Assets -> Animation -> Crop -> Tree" altındaki "Tree" yi sürükleyip bırakıyoruz. "Top" objesinin "Sprite Renderer" bileşenin "Sprite" değerine "BlueSpruce_0" değer ataması yapıyoruz, "Additional Settings -> Order in Layer" değerini "1" olarak güncelliyoruz. "Trunk" objesinin "Sprite Renderer" bileşenin "Sprite" değerine "BlueSpruce_3" değer ataması yapıyoruz.

* Oluşturduğumuz "Tree" objesini daha sonra kullanabilmek için "Assets" klasörü altına "Prefabs" klasörünü oluşturuyoruz. "Hierarchy" deki "Tree" objesini buraya sürüklüyoruz.