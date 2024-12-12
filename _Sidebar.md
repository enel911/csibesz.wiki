body {
    background-color: black;
    color: white;
    font-family: Arial, sans-serif;
}

header {
    text-align: center;
    padding: 20px;
}

header h1 {
    font-size: 48px;
    font-weight: bold;
}

main {
    padding: 20px;
}

main section {
    margin-bottom: 40px;
}

main section h2 {
    font-size: 24px;
    font-weight: bold;
    margin-bottom: 20px;
}

main section p {
    margin-bottom: 10px;
}

main section ul {
    list-style: none;
    padding: 0;
}

main section ul li {
    margin-bottom: 10px;
}

footer {
    text-align: center;
    padding: 20px;
}

footer p {
    font-size: 12px;
}
/* Egy kép 50% szélességre és arányosan skálázva */
img {
    width: 50%;
    height: auto; /* Az arányokat megtartja */
  }
  
  /* Egy kép 200px szélesre és 150px magasra vágva */
  img {
    width: 200px;
    height: 150px;
    object-fit: cover; /* A kép kitölti a területet, levágva a felesleget */
  }