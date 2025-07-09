<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Welcome to SSC World</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Segoe UI', sans-serif;
      overflow: hidden;
    }

    .container {
      display: flex;
      transition: transform 0.7s ease-in-out;
      width: 200vw; /* 2 slides side by side */
    }

    .slide {
      width: 100vw;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      flex-direction: column;
      text-align: center;
    }

    .slide1 {
      background: linear-gradient(135deg, #004aad, #0077ff);
      color: white;
    }

    .slide2 {
      background: #f0f2f5;
      color: #004aad;
    }

    h1 {
      font-size: 3r
