* "Hierarchy" panelinden sağ tıkla açılan menüden "Create Empty" ile obje oluşturup, "Player" ismini veriyoruz.
   * Bu objenin içerisine aynı yöntemle bir obje oluşturup **body** ismini veriyoruz. "Inspector" de "Layer" combosundan "Add Layer" butonuna basıyoruz. "Sorting Layer" içerisinden yeni bir layer oluşturup "Instance" ismini veriyoruz. "body" seçiliyken "Inspector" de "Sprite Renderer" içerisinden "Additional Settings -> Sorting  Layer" değerini "Instances", "Additional Settings -> Order in Layer" değerini "1" olarak güncelliyoruz. "customised_farmer_0" sprite'ını seçiyoruz.
   * **hair** isminde obje oluşturup, "Sprite Renderer -> Additional Settings" dan "Sorting Layer": "Instances", "Order in Layer": 2 olarak ayarlıyoruz. "customised_hair_0" sprite'ını seçiyoruz.
   * **hat** isminde obje oluşturup, "Sprite Renderer -> Additional Settings" dan "Sorting Layer": "Instances", "Order in Layer": 3 olarak ayarlıyoruz. "Transparent16x16" sprite'ını seçiyoruz.
   * **arms** isminde obje oluşturup, "Sprite Renderer -> Additional Settings" dan "Sorting Layer": "Instances", "Order in Layer": 4 olarak ayarlıyoruz. "customised_farmer_6" sprite'ını seçiyoruz.
   * **equippedItem** isminde obje oluşturup, "Sprite Renderer -> Additional Settings" dan "Sorting Layer": "Instances", "Order in Layer": 5 olarak ayarlıyoruz. "Transparent16x16" sprite'ını seçiyoruz.
   * **tool** isminde obje oluşturup, "Sprite Renderer -> Additional Settings" dan "Sorting Layer": "Instances", "Order in Layer": 6 olarak ayarlıyoruz. "Transparent16x16" sprite'ını seçiyoruz.
   * **toolEffect** isminde obje oluşturup, "Sprite Renderer -> Additional Settings" dan "Sorting Layer": "Instances", "Order in Layer": 7 olarak ayarlıyoruz. "Transparent16x16" sprite'ını seçiyoruz.

* "Player" objesine "Rigidbody 2D" bileşeni ekliyoruz ve aşağıdaki ayarları set ediyoruz.
   * "Angular Drag": 0
   * "Gravity Scale": 0
   * "Collision Detection": Continuous
   * "Interpolate": Interpolate
   * "Constraints -> Freeze Rotation: Z"

* "Player" objesine "Sorting Group" bileşenini ekliyoruz. "Sorting Layer": "Instances", "Order in Layer": 0 olarak ayarlıyoruz. 
