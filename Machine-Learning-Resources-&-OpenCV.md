Mostly Java/Scala OpenCV resources but there are some tutorials for other languages/frameworks, if they do a good job explaining things.

# Library reading room

[What is the best face detector model?](https://medium.com/pythons-gurus/what-is-the-best-face-detector-ab650d8c1225)

[Description of the three available face recognizers](https://www.superdatascience.com/blogs/opencv-face-recognition) in OpenCV. (Not SFace).

[How LBPH recognition works](https://towardsdatascience.com/face-recognition-how-lbph-works-90ec258c3d6b)

[Face recognition with OpenCV](https://docs.opencv.org/2.4/modules/contrib/doc/facerec/facerec_tutorial.html)

# Setup 

**FIRST OF ALL** - here is an accessible [crash course](https://github.com/NetLogo/Vid-Extension/blob/c5177714cb2de0783ad639a7bc1a63978e678200/BUILDING.md) for how OpenCV, JavaCV, JavaCPP dependencies are related, and how to build it for each platform. It's not you it's them.


* Platform-specific setup using `sbt-javacpp` presets. Also a very good example of Akka stream processing (advanced stuff here):

    https://github.com/duanebester/streaming-ocr


* Another, slightly different way to do the above:
   
    https://github.com/pupudu/javacv-examples/blob/master/OpenCV2_Cookbook/build.sbt


* The JavaCV SBT plugin - here specifically explains how to build for other platforms

    https://github.com/bytedeco/sbt-javacv


* JavaCV - what JavaCV SBT wraps, also has manual JAR install instructions

   https://github.com/bytedeco/javacv


# Face detection

## Deep net

* OpenCV cookbook example

    [Ex1FaceDetection.scala](https://github.com/bytedeco/javacv-examples/blob/67e24bd993f18e34bd9b4195cdf7c26ff80c34ba/OpenCV_Cookbook/src/main/scala/opencv_cookbook/chapter15/Ex1FaceDetection.scala)

* DNN detection question and tutorial (Haar has awful results):
    
    https://stackoverflow.com/questions/63122406/face-recognition-does-not-detect-any-with-opencv
    https://learnopencv.com/face-detection-opencv-dlib-and-deep-learning-c-python/
    https://towardsdatascience.com/face-detection-models-which-to-use-and-why-d263e82c302c

* TUTORIAL: Face detection pipeline with Akka

    https://beachape.com/blog/2016/03/14/scala-and-opencv-ep-2-akka-face-detector/

## Haar Cascade (do not use, for reference only)

* OpenCV classifier data for Haar cascade classifier:

    https://github.com/opencv/opencv/tree/master/data/haarcascades
  


* A very simple method to detect a face with a classifier and draw a bounding rectangle around it (2016)

    [https://github.com/PhilAndrew/scalaopencv...](https://github.com/PhilAndrew/scalaopencv/blob/55a29225cc6c5b445c801d7d10bd009e0c397a20/src/main/scala/works/DetectFaceDemo.scala)


* Ancient face detection code, says "Scala" but the project is Java. (2013)

    https://github.com/vspiewak/opencv-scala-sample/blob/master/src/main/java/FaceDetector.java 


* TUTORIAL: [Facial Recognition Using OpenCV In Java: A Developer‘s Guide](https://www.bomberbot.com/java/facial-recognition-using-opencv-in-java-a-developers-guide/)


* TUTORIAL: [Image Processing in Java – Face Detection](https://www.geeksforgeeks.org/image-processing-in-java-face-detection/)


* ExoVisix - Advanced example with multiple classifiers and video frame grabbers: 

    https://github.com/anupsarkar-dev/ExoVisix/blob/master/src/application/FaceDetector.java

## RetinaFace

Supposed to be THE best open-source model. 

Output is here -  particularly the 10x landmark matrix that we MIGHT be able to use with SFACE align and crop.

https://docs.openvino.ai/archive/2021.3/omz_models_model_retinaface_resnet50.html

Original question and code is here: https://stackoverflow.com/questions/76497427/javacv-dnn-retinaface-model-how-to-get-the-face-and-landmark-information

Caffemodel: https://github.com/cholihao/Retinaface-caffe/tree/master/caffemodel 
Why is the file so small?

# Face recognition

* A recognition service from an ML course - DNN and embeddings:

     https://github.com/iproduct/course-ml/blob/main/10-ml-h2o/src/main/java/org/iproduct/ml/h2o/opencv/FaceRecognition.java

* "The solution is very inefficient in its current form as the training model is built at each run, however it shows what's needed to make it work." (2019)

    [OpenCVFaceRecognizer](https://github.com/bytedeco/javacv/blob/master/samples/OpenCVFaceRecognizer.java)


* Recognizer class with the `match()` function for feature comparisons (detect similar faces)

    https://docs.opencv.org/4.x/javadoc/org/opencv/objdetect/FaceRecognizerSF.html

    The C++ version of usage is [here](https://docs.opencv.org/4.x/d0/dd4/tutorial_dnn_face.html)

    ❗ ❗ ❗ [Example of modern YUNET/SF detection/comparison](    https://github.com/opencv/opencv_zoo/issues/195)

    [isFaceSimilar()](https://github.com/rh-id/a-jarwis/blob/6715e14c6968b80eb4db1f3bf357d10fa4b69a4f/ml-engine/src/main/java/m/co/rh/id/a_jarwis/ml_engine/provider/component/FaceEngine.java#L184)

    Java version of comparing faces but using any recognizer [example](https://answers.opencv.org/question/220163/face-embedding-calculation-from-java/)

* Android example with face recognition and pretty involving face-matching:

    https://github.com/thfhongfeng/AndroidAppTemplate/blob/master/lib_face_dr/src/main/java/com/pine/app/lib/face/matcher/opencv/algorithm/SFMatchAlgorithm.java


* ExoVisix example (see detection example above)
    
    https://github.com/anupsarkar-dev/ExoVisix/blob/master/src/application/FaceRecognizer.java

* An approach to unsupervised clustering of unknown faces:
 
    https://bitsearch.blogspot.com/2013/02/unsupervised-face-clustering-with-opencv.html


# All-together tutorials

* C# - a very impressive runnable and online demo of face detection/recognition:

    https://facerec.gjung.com/FaceDetection

* (Python) - Detect, embed, recognize with OpenCV: https://pyimagesearch.com/2018/09/24/opencv-face-recognition/


# Similarity search

* A very good [StackOverflow response](https://stackoverflow.com/questions/11541154/checking-images-for-similarity-with-opencv), describing methods, with code examples: 

* OpenCV [Template search docs](https://docs.opencv.org/4.x/d4/dc6/tutorial_py_template_matching.html)

* DiskANN library
    https://github.com/microsoft/DiskANN

* Nearest-neighbor vector search - [Facebook FIASS](https://engineering.fb.com/2017/03/29/data-infrastructure/faiss-a-library-for-efficient-similarity-search/)


# Object detection / other


* YOLO
    https://opencv-tutorial.readthedocs.io/en/latest/yolo/yolo.html

* Object detection tutorial for Java/Android
    https://docs.opencv.org/3.4/d0/d6c/tutorial_dnn_android.html
