1. SurfaceViewにコールバックを設定
1. BarcodeDetectorをProcessorを設定する
1. CameraSourceをBarcodeDetectorを設定
1. SurfaceViewの準備ができたらCameraSourceを開始  
   →バーコード読取画面が起動する
1. バーコードが認識されたらProcessorのreceiveDetectionsが呼ばれる  
   →何らかの処理