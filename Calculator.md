This is the documentation for my graphical calculator interface. All code used in the calculator is my own.

    <button class="numinput-top" id="button1" onclick="input1()">1</button>

    function input1(){
      if (num === 1){
          document.getElementById("num1").innerHTML = document.getElementById("num1").innerHTML + "1"
          } else if (num === 2){
            document.getElementById("num2").innerHTML = document.getElementById("num2").innerHTML + "1"
          }
    }

The JavaScript above is the code written for one of the number buttons on the calculator. The top half tests to see if the 'num' variable is equal to one, and then adds a 'zero' to the end of the string, mimicking an actual calculator. The bottom half tests to see if the 'num' variable is equal to two and then adds the 'zero' to the end of the string. I have only included one number function because although there are ten, there are only a few slight alterations between them. I used a function so that the button can be clicked at any time.

    <button class="inputted" id="num1" onclick="switchnum1()"></button>

    function switchnum1(){
      num = 1
      document.getElementById("num1").innerHTML = ""
      document.getElementById("num1").className = "selected"
      document.getElementById("num2").className = "inputted"
    }


The preceding code changes the 'num' variable to '1' and clears the 'num1' button. The 'num1' button displays the first number involved in the equation. This is also repeated later in the form of the second button. The 'num' variable manages which number is actively being changed, the first or the second. It also resets the 'num1' button by removing all the text and replacing it with nothing, shown by two quotation marks directly next to each other (""). The two lines of code at the bottom manage which number is shown to be selected, it adds no functionality but it makes it easier for the user. it does this through classes, the "selected" class is the exact same as the "inputted" class except it adds a red border to the selected one.

    <button class="signinput" id="multiply" onclick="multiply()">Multiply</button>

    function multiply(){
      sign = 1
      document.getElementById("sign").innerHTML = "*"
        switchnum2()
    }


This code block sets the 'sign' variable to '1' which is used to identify the code needed later, in the calculation process. After the 'sign' variable has been set to '1', the 'sign' element is targeted and the text within it is changed to the sign, in this case the multiplication sign (*), to communicate to the user what function they are carrying out. It then automatically switches the number being edited to '2' by calling upon the function explained earlier, this saves time for the user, preventing them from having to manually switch.

    function reset(){
      document.getElementById("num1").innerHTML = ""
      document.getElementById("sign").innerHTML = ""
      document.getElementById("num2").innerHTML = ""
      document.getElementById("calculate").innerHTML = ""
      num = 1
      sign = 0
    }

This function resets the calculator back to its default state (what it is when the webpage is reloaded) by setting each of the elements that are being changed to nothing, and setting all variables involved to their default state. This is called upon by a button, using the 'onclick' attribute.
    
    function solve(){
      if (sign === 1){
          answer = parseInt(document.getElementById("num1").innerHTML) *    parseInt(document.getElementById("num2").innerHTML)
      }
      document.getElementById("calculate").innerHTML = answer
    }

This is just a small section of the actual calculating code. First, (I didn't include this here for simplicity's sake) it tests whether one of the 'num' variables is equal to Pi. Then it checks to see if the 'sign' variable mentioned earlier is equal to a certain value and then executes the calculation code that corresponds to the sign being used.

    function recyc(){
      document.getElementById("num1").innerHTML = document.getElementById("calculate").innerHTML
      document.getElementById("sign").innerHTML = ""
      document.getElementById("num2").innerHTML = ""
      document.getElementById("calculate").innerHTML = ""
      num = 2
      sign = 0
      }

This code block recycles the answer and sets it as the first 'num' element. It clears all other elements that are being changed during the calculations and then sets the 'num' variable to '2' and the sign variable to '0' (this just changes the sign to an unassigned value).

    function pi() {
            if (num === 1){
          document.getElementById("num1").innerHTML = Math.PI
          } else if (num === 2){
            document.getElementById("num2").innerHTML = Math.PI
          }
    }

This function is called upon when the 'Pi' button is pressed. It checks the value of the 'num' variable and sets the corresponding number to Pi.