The image processor is the module which takes as input images from the webcam and turns them into BlindBoard objects, which are then used to deduce the current state of the game.

## Calibration
At the start of the game, we start by calibrating the image processor using two images: 
* the image of the empty chessboard
* the image of the chessboard with all pieces in their initial position

### Identifying the squares
The image of the empty chessboard is used to map a grid to the chessboard, determining the positon of each square. This is done using a [Hough lines detector](http://scikit-image.org/docs/dev/auto_examples/edges/plot_line_hough_transform.html) applied to the image of the empty chessboard after applying a [Canny filter](http://scikit-image.org/docs/dev/auto_examples/edges/plot_canny.html) to it.
We select the most significant 8 horizontal and vertical Hough lines, and compute their intersections to obtain the coordinates of the edges of the 64 squares of the chessboard. 

<img src="https://cloud.githubusercontent.com/assets/7629631/12695780/72cc26f0-c750-11e5-952d-5360da6bb1a4.png" width="300">

### Training the color classifier
The image of the chessboard in initial position is then used to train a color classifier, which takes as input the image of an occupied square and determines the color (`BLACK` or `WHITE`) of the corresponding piece.
The classifier is a [nearest neighbour classifier](http://scikit-learn.org/stable/modules/generated/sklearn.neighbors.NearestNeighbors.html#sklearn.neighbors.NearestNeighbors).
The input data to the classifier is the average color of the piece ; the exact region of the piece is detected for each square using a mask derived from [Otsu thresholding](https://en.wikipedia.org/wiki/Otsu%27s_method) applied to the original image.

The colors are encoded in [Lab space](https://en.wikipedia.org/wiki/Lab_color_space) instead of RGB, as the Lab space is meant to be a more accurate reflection of human color perception, in the sense that the euclidian distance between two colors in Lab space  reflects the 'closeness' perceived by the human eye between two colors. (A difference of < 2 in Lab space is deemed 'just noticeable' by the human eye).

<img src="http://www.colourphil.co.uk/images/lab_colourspace_3.jpg" width="300">

## BlindBoard prediction

When a new image comes in, we apply the 'square grid' to isolate each square, and for each square, we determine whether it is occupied (thus building an 'occupancy matrix'), and if it is, we estimate the color of the piece.

<img src="https://cloud.githubusercontent.com/assets/7629631/12695783/8bb3ffbc-c750-11e5-9273-ff0baeb3cc95.png" width="300">

### Occupancy matrix estimation
To build the occupancy matrix, we take the absolute difference between the current image and the empty chessboard image. We perform these computations on the grayscale images (meaning that each pixel is only encoded by a single intensity value ranging from 0 to 255). We also perform [gamma corrections](https://en.wikipedia.org/wiki/Gamma_correction) on both input images and on the difference to increase the sensitivity of the detector. (However, a sweet spot needs to be found in the gamma values, because a low gamma would yield an image that is too noisy). We use gamma values of `0.1` for the input correction and `0.3` for the correction of the difference image.
We then apply Otsu thresholding to the difference image, and for each square, we say that it is occupied if more than 20% of its pixels are white.

<img src="https://cloud.githubusercontent.com/assets/7629631/12695782/8906ffbc-c750-11e5-828b-789e47197e6e.png" width="300">

### Color classification
Once we have the occupancy matrix, we use the color classifier that was trained on the original image to determine the color of the occupied squares. The input features are computed in the same way as for the training step.


 


