This is the documentation for my graphical calculator interface. All code used in the calculator is my own.

    <button class="numinput-top" id="button1" onclick="input1()">1</button>

    function input1(){
      if (num === 1){
          document.getElementById("num1").innerHTML = document.getElementById("num1").innerHTML + "1"
          } else if (num === 2){
            document.getElementById("num2").innerHTML = document.getElementById("num2").innerHTML + "1"
          }
    }