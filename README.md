# X-ray Lab

Kitefin Imaging's X-ray Lab, for Starter School's Shortcut Challenge: test a chest X-ray AI, find the shortcut it learned, retrain it, and check it on 300 X-rays it has never seen. One static page. Your work stays in your own browser (localStorage); nothing is uploaded anywhere. The AI's last layer is trained in your browser on picture features computed ahead of time.

This is AI testing practice, not medical advice. The X-rays belong to other people. Nothing here looks at your own body.

## Data and credits
- Children's chest X-rays: Daniel Kermany, Kang Zhang and Michael Goldbaum (2018), "Labeled Optical Coherence Tomography (OCT) and Chest X-Ray Images for Classification", Mendeley Data, version 2, doi:10.17632/rscbjbr9sj.2, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Copy used: the Hugging Face mirror hf-vision/chest-xray-pneumonia (the same 5,856 pictures, CC BY 4.0). Changes: pictures shrunk and turned to grayscale; picture features computed with MobileNet V1.
- Adults' and older children's chest X-rays: NIH Clinical Center (data provider). Download site: https://nihcc.app.box.com/v/ChestXray-NIHCC. Citation: Xiaosong Wang, Yifan Peng, Le Lu, Zhiyong Lu, Mohammadhadi Bagheri and Ronald M. Summers, "ChestX-ray8: Hospital-scale Chest X-ray Database and Benchmarks on Weakly-Supervised Classification and Localization of Common Thorax Diseases", IEEE CVPR 2017, pages 3462–3471. Changes: pictures shrunk; on the practice X-rays an "R" tag and extra brightness were added for practice.
- Picture model: MobileNet V1 1.0 224 from [TensorFlow Models](https://github.com/tensorflow/models/blob/master/research/slim/nets/mobilenet_v1.md) (Apache 2.0). Only its features are shipped.
- In the Lab, "Hospital A" is the children's X-ray set and "Hospital B" is the NIH set.
