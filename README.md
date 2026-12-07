# Ex05 Image Carousel
## Date:07-12-2026

## AIM
To create a Image Carousel using React 

## ALGORITHM
### STEP 1 Initial Setup:
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM
## App.jsx
```jsx

import React, { useState, useEffect } from "react";
import "./App.css";

function App() {
  const images = [
  "/images/image1.jpg",
  "/images/image2.jpg",
  "/images/image3.jpg",
  "/images/image4.jpg"
];

  const [currentIndex, setCurrentIndex] = useState(0);

  const nextImage = () => {
    setCurrentIndex((currentIndex + 1) % images.length);
  };

  const previousImage = () => {
    setCurrentIndex(
      (currentIndex - 1 + images.length) % images.length
    );
  };

  useEffect(() => {
    const interval = setInterval(() => {
      setCurrentIndex((prevIndex) =>
        (prevIndex + 1) % images.length
      );
    }, 3000);

    return () => clearInterval(interval);
  }, [images.length]);

  return (
    <div className="container">
      <h1>Image Carousel</h1>

      <div className="carousel">
        <button onClick={previousImage}>❮</button>

        <img
          src={images[currentIndex]}
          alt="Carousel"
        />

        <button onClick={nextImage}>❯</button>
      </div>

      <p>
        Image {currentIndex + 1} of {images.length}
      </p>
    </div>
  );
}

export default App;
```
## App.css
```css

.container {
  text-align: center;
  margin-top: 50px;
  font-family: Arial, sans-serif;
}

h1 {
  color: #333;
}

.carousel {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  margin-top: 30px;
}

.carousel img {
  width: 600px;
  height: 350px;
  object-fit: cover;
  border-radius: 10px;
}

button {
  padding: 12px 18px;
  font-size: 20px;
  cursor: pointer;
  background-color: #2563eb;
  color: white;
  border: none;
  border-radius: 5px;
}

button:hover {
  background-color: #1e40af;
}

p {
  font-size: 18px;
  color: #555;
}
```
## index.css
```css

body {
  margin: 0;
  padding: 0;
  background-color: #f0f4f8;
}
```


## OUTPUT

![alt text](<images/Screenshot (248).png>)

![alt text](<images/Screenshot (249).png>)

![alt text](<images/Screenshot (250).png>)

![alt text](<images/Screenshot (251).png>)


## RESULT
The program for creating Image Carousel using React is executed successfully.