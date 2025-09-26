# image-grayscale-using-opencv
import cv2

# Load a color image
img = cv2.imread("pic.jpeg")

# Convert the image from BGR to Grayscale
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Show the grayscale image
cv2.imshow("Gray", gray)
cv2.waitKey(0)
cv2.destroyAllWindows()
