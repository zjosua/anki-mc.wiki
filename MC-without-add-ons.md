These note types implement MC questions without the use of Python add-ons, which allows them to be used on mobile devices and on ankiweb. As a tradeoff, it's a bit of a hack, since all the content is on the back of the cards.

The cards use only html and javascript.
***
**Answers**<br />
If five choices are presented, the Answers field must contain a string of five numbers (0 for wrong statements that should not be ticked or 1 for correct statements that should be ticked), separated by a single space, without leading or trailing spaces.<br />
The JS code also uses the string you enter in the Answers field to determine the numer of answers to correct. If you want to create a question with only the answers "correct" or "wrong", type these in MC_1 and MC_2 and provide only two digits in  the Answer field.<br />
As an example, if the statments in the fields MC_2 and MC_5 are correct, the Answers field should contain `0 1 0 0 1`.<br />
Type A and Type E questions must have exactly on correct answer.

For Type E questions it is a little different:<br />
* `1 0 0 0 0` means Statement a) and Statement b) are correct, and Statement b) is the cause of Statement a)
* `0 1 0 0 0` means Statement a) and Statement b) are correct, but Statement b) is not the cause of Statement a)
* `0 0 1 0 0` means Statement a) is correct, Statement b) is incorrect
* `0 0 0 1 0` means Statement a) is incorrect, Statement b) is correct
* `0 0 0 0 1` means Statement a) and Statement b) are incorrect

**Front Template for all cards**
```html
click "Show Answer" to view the question
<div class="hidden">{{Title}}</div>
```

**Styling for all cards**
```css
.card {
 font-family: arial;
 font-size: 20px;
 text-align: left;
 color: black;
 background-color: white;
}

.small {
 font-size: 15px;
}

table, td, th {
 border: 1px solid black;
 border-collapse: collapse;
}

.correct {
	background-color: Lime;
}

.wrong {
	background-color: OrangeRed;
}

.hidden {
  /* guarantees a consistent width across front and back */
  font-weight: bold;
  display: block;
  line-height:0;
  height: 0;
  overflow: hidden;
  visibility: hidden;
}
```

***
### MC type A
Fields:
* Title
* Question
* MC_1
* MC_2
* MC_3
* MC_4
* MC_5
* Answers
* Sources
* Extra 1

Back Template
```javascript
<script>
function shuffle(array) {
  var currentIndex = array.length, temporaryValue, randomIndex;

  // While there remain elements to shuffle...
  while (0 !== currentIndex) {

    // Pick a remaining element...
    randomIndex = Math.floor(Math.random() * currentIndex);
    currentIndex -= 1;

    // And swap it with the current element.
    temporaryValue = array[currentIndex];
    array[currentIndex] = array[randomIndex];
    array[randomIndex] = temporaryValue;
  }

  return array;
}

function onShuffle() {
	var solutions = document.getElementById("MC_solutions").innerHTML;
	solutions = solutions.split(" ");
	for (i = 0; i < solutions.length; i++) {
		solutions[i] = Number(solutions[i]);
	}
	
	var output = document.getElementById("output");
	
	var qrows = document.getElementById("qtable").getElementsByTagName("tr");
	
	var qanda = new Array();
	
	for (i = 0; i < qrows.length - 1; i++) {
		qanda[i] = new Object();
		qanda[i].question = qrows[i+1].getElementsByTagName("td")[1].innerHTML;
		qanda[i].answer = solutions[i];
	}
	
	qanda = shuffle(qanda);
	
	var mc_solutions = new String();
	
	for (i = 0; i < qrows.length - 1; i++) {
		qrows[i+1].getElementsByTagName("td")[1].innerHTML = qanda[i].question;
		solutions[i] = qanda[i].answer;
		mc_solutions += qanda[i].answer + " ";
	}
	mc_solutions = mc_solutions.substring(0, mc_solutions.lastIndexOf(" "));
	document.getElementById("MC_solutions").innerHTML = mc_solutions;
	
	document.getElementById("qtable").HTML = qrows;
}

function onShowAnswer() {
	var solutions = document.getElementById("MC_solutions").innerHTML;
	solutions = solutions.split(" ");
	for (i = 0; i < solutions.length; i++) {
		solutions[i] = Number(solutions[i]);
	}
	
	var output = document.getElementById("output");
	
	var atable = document.getElementById("qtable").cloneNode(true);
	atable.setAttribute("id", "atable");
	output.innerHTML = "richtige Antworten:<br />" + atable.outerHTML;
	
	var qrows = document.getElementById("qtable").getElementsByTagName("tr");
	var arows = document.getElementById("atable").getElementsByTagName("tr");
	
	for (i=0; i<solutions.length; i++) {
		arows[i+1].getElementsByTagName("td")[0].getElementsByTagName("input")[0].checked = solutions[i] ? true : false;
		if (solutions[i] && qrows[i+1].getElementsByTagName("td")[0].getElementsByTagName("input")[0].checked) {
			qrows[i+1].setAttribute("class", "correct");
		} else if (!solutions[i] && qrows[i+1].getElementsByTagName("td")[0].getElementsByTagName("input")[0].checked == false){
			qrows[i+1].setAttribute("class", "correct");
		} else {
			qrows[i+1].setAttribute("class", "wrong");
		}
	}
	document.getElementById("BtnShowAnswer").disabled = true;
	document.getElementById("BtnShuffle").disabled = true;
	
	document.getElementById("sources").classList.remove("hidden");
	document.getElementById("extra1").classList.remove("hidden");
}

document.addEventListener("DOMContentLoaded", function() {setTimeout(function() {onShuffle();}, 1)}, false);
</script>

{{#Title}}<h3 id="myH1">{{Title}}</h3>{{/Title}}
{{#Question}}<p>{{Question}}</p>{{/Question}}
<form>
	<table style="boder: 1px solid black" id="qtable">
		<tbody>
			<tr>
				<th></th><th>Answers</th>
			</tr>
			{{#MC_1}}<tr>
				<td style="text-align: center"><input name="MC_A" type="radio" value="1"></td>
				<td>{{MC_1}}</td>
			</tr>{{/MC_1}}
			{{#MC_2}}<tr>
				<td style="text-align: center"><input name="MC_A" type="radio" value="1"></td>
				<td>{{MC_2}}</td>
			</tr>{{/MC_2}}
			{{#MC_3}}<tr>
				<td style="text-align: center"><input name="MC_A" type="radio" value="1"></td>
				<td>{{MC_3}}</td>
			</tr>{{/MC_3}}
			{{#MC_4}}<tr>
				<td style="text-align: center"><input name="MC_A" type="radio" value="1"></td>
				<td>{{MC_4}}</td>
			</tr>{{/MC_4}}
			{{#MC_5}}<tr>
				<td style="text-align: center"><input name="MC_A" type="radio" value="1"></td>
				<td>{{MC_5}}</td>
			</tr>{{/MC_5}}
		</tbody>
	</table>
</form>
<div class="hidden" id="MC_solutions">{{Answers}}</div>
<button id="BtnShuffle" onclick="onShuffle()">Shuffle</button>
<button id="BtnShowAnswer" onclick="onShowAnswer()">Show Answer</button>
<p id="output"></p>
{{#Sources}}<p class="small hidden" id="sources"><b>Sources:</b><br />{{Sources}}</p>{{/Sources}}
{{#Extra 1}}<p class="small hidden" id="extra1"><b>Extra 1:</b><br />{{Extra 1}}</p>{{/Extra 1}}
```
***
### MC type E
Fields:
* Title
* Statement a)
* Statement b)
* Answers
* Sources
* Extra 1

Back Template
```javascript
<script>
function onShowAnswer() {
	var solutions = document.getElementById("MC_solutions").innerHTML;
	solutions = solutions.split(" ");
	for (i = 0; i < solutions.length; i++) {
		solutions[i] = Number(solutions[i]);
	}
	
	var output = document.getElementById("output");
	
	var atable = document.getElementById("qtable").cloneNode(true);
	atable.setAttribute("id", "atable");
	output.innerHTML = "richtige Antworten:<br />" + atable.outerHTML;
	
	var qrows = document.getElementById("qtable").getElementsByTagName("tr");
	var arows = document.getElementById("atable").getElementsByTagName("tr");
	
	for (i=0; i<solutions.length; i++) {
		arows[i+1].getElementsByTagName("td")[0].getElementsByTagName("input")[0].checked = solutions[i] ? true : false;
		if (solutions[i] && qrows[i+1].getElementsByTagName("td")[0].getElementsByTagName("input")[0].checked) {
			qrows[i+1].setAttribute("class", "correct");
		} else if (!solutions[i] && qrows[i+1].getElementsByTagName("td")[0].getElementsByTagName("input")[0].checked == false){
			qrows[i+1].setAttribute("class", "correct");
		} else {
			qrows[i+1].setAttribute("class", "wrong");
		}
	}
	document.getElementById("BtnShowAnswer").disabled = true;
	document.getElementById("BtnShuffle").disabled = true;
	
	document.getElementById("sources").classList.remove("hidden");
	document.getElementById("extra1").classList.remove("hidden");
}
</script>

{{#Title}}<h3 id="myH1">{{Title}}</h3>{{/Title}}
{{#Statement a)}}<p>a) {{Statement a)}}</p>{{/Statement a)}}
<p>because</p>
{{#Statement b)}}<p>b) {{Statement b)}}</p>{{/Statement b)}}
<form>
	<table style="boder: 1px solid black" id="qtable">
		<tbody>
			<tr>
				<th></th><th>Answers</th>
			</tr>
			<tr>
				<td style="text-align: center"><input name="MC_E" type="radio" value="1"></td>
				<td>Statement a) and Statement b) are correct, and Statement b) is the cause of Statement a)</td>
			</tr>
			<tr>
				<td style="text-align: center"><input name="MC_E" type="radio" value="1"></td>
				<td>Statement a) and Statement b) are correct, but Statement b) is not the cause of Statement a)</td>
			</tr>
			<tr>
				<td style="text-align: center"><input name="MC_E" type="radio" value="1"></td>
				<td>Statement a) is correct, Statement b) is incorrect</td>
			</tr>
			<tr>
				<td style="text-align: center"><input name="MC_E" type="radio" value="1"></td>
				<td>Statement a) is incorrect, Statement b) is correct</td>
			</tr>
			<tr>
				<td style="text-align: center"><input name="MC_E" type="radio" value="1"></td>
				<td>Statement a) and Statement b) are incorrect</td>
			</tr>
		</tbody>
	</table>
</form>
<div class="hidden" id="MC_solutions">{{Answers}}</div>
<button id="BtnShowAnswer" onclick="onShowAnswer()">Show Answer</button>
<p id="output"></p>
{{#Sources}}<p class="small hidden" id="sources"><b>Sources:</b><br />{{Sources}}</p>{{/Sources}}
{{#Extra 1}}<p class="small hidden" id="extra1"><b>Extra 1:</b><br />{{Extra 1}}</p>{{/Extra 1}}
```
***
### MC type Kprim
Fields:
* Title
* Question
* MC_1
* MC_2
* MC_3
* MC_4
* Answers
* Sources
* Extra 1

Back Template
```javascript
<script>
function shuffle(array) {
  var currentIndex = array.length, temporaryValue, randomIndex;

  // While there remain elements to shuffle...
  while (0 !== currentIndex) {

    // Pick a remaining element...
    randomIndex = Math.floor(Math.random() * currentIndex);
    currentIndex -= 1;

    // And swap it with the current element.
    temporaryValue = array[currentIndex];
    array[currentIndex] = array[randomIndex];
    array[randomIndex] = temporaryValue;
  }

  return array;
}

function onShuffle() {
	var solutions = document.getElementById("MC_solutions").innerHTML;
	solutions = solutions.split(" ");
	for (i = 0; i < solutions.length; i++) {
		solutions[i] = Number(solutions[i]);
	}
	
	var output = document.getElementById("output");
	
	var qrows = document.getElementById("qtable").getElementsByTagName("tr");
	
	var qanda = new Array();
	
	for (i = 0; i < qrows.length - 1; i++) {
		qanda[i] = new Object();
		qanda[i].question = qrows[i+1].getElementsByTagName("td")[2].innerHTML;
		qanda[i].answer = solutions[i];
	}
	
	qanda = shuffle(qanda);
	
	var mc_solutions = new String();
	
	for (i = 0; i < qrows.length - 1; i++) {
		qrows[i+1].getElementsByTagName("td")[2].innerHTML = qanda[i].question;
		solutions[i] = qanda[i].answer;
		mc_solutions += qanda[i].answer + " ";
	}
	mc_solutions = mc_solutions.substring(0, mc_solutions.lastIndexOf(" "));
	document.getElementById("MC_solutions").innerHTML = mc_solutions;
	
	document.getElementById("qtable").HTML = qrows;
}

function onShowAnswer() {
	var solutions = document.getElementById("MC_solutions").innerHTML;
	solutions = solutions.split(" ");
	for (i = 0; i < solutions.length; i++) {
		solutions[i] = Number(solutions[i]);
	}
	
	var output = document.getElementById("output");
	
	var atable = document.getElementById("qtable").cloneNode(true);
	atable.setAttribute("id", "atable");
	output.innerHTML = "richtige Antworten:<br />" + atable.outerHTML;

	var qrows = document.getElementById("qtable").getElementsByTagName("tr");
	var arows = document.getElementById("atable").getElementsByTagName("tr");
	
	for (i = 0; i < qrows.length - 1; i++) {
		arows[i+1].getElementsByTagName("td")[solutions[i] ? 0 : 1].getElementsByTagName("input")[0].checked = true;
		if (solutions[i] && qrows[i+1].getElementsByTagName("td")[0].getElementsByTagName("input")[0].checked) {
			qrows[i+1].setAttribute("class", "correct");
		} else if (!solutions[i] && qrows[i+1].getElementsByTagName("td")[1].getElementsByTagName("input")[0].checked){
			qrows[i+1].setAttribute("class", "correct");
		} else {
			qrows[i+1].setAttribute("class", "wrong");
		}
	}
	document.getElementById("BtnShowAnswer").disabled = true;
	document.getElementById("BtnShuffle").disabled = true;
	
	document.getElementById("sources").classList.remove("hidden");
	document.getElementById("extra1").classList.remove("hidden");
}

document.addEventListener("DOMContentLoaded", function() {setTimeout(function() {onShuffle();}, 1)}, false);
</script>

{{#Title}}<h3>{{Title}}<br /></h3>{{/Title}}
{{#Question}}<p>{{Question}}</p>{{/Question}}
<form>
	<table style="boder: 1px solid black" id="qtable">
		<tbody>
			<tr>
				<th>correct</th><th>wrong</th><th>Statement</th>
			</tr>
			{{#MC_1}}<tr>
				<td style="text-align: center"><input name="ans_1" type="radio" value="1"></td>
				<td style="text-align: center"><input name="ans_1" type="radio" value="0"></td>
				<td>{{MC_1}}</td>
			</tr>{{/MC_1}}
			{{#MC_2}}<tr>
				<td style="text-align: center"><input name="ans_2" type="radio" value="1"></td>
				<td style="text-align: center"><input name="ans_2" type="radio" value="0"></td>
				<td>{{MC_2}}</td>
			</tr>{{/MC_2}}
			{{#MC_3}}<tr>
				<td style="text-align: center"><input name="ans_3" type="radio" value="1"></td>
				<td style="text-align: center"><input name="ans_3" type="radio" value="0"></td>
				<td>{{MC_3}}</td>
			</tr>{{/MC_3}}
			{{#MC_4}}<tr>
				<td style="text-align: center"><input name="ans_4" type="radio" value="1"></td>
				<td style="text-align: center"><input name="ans_4" type="radio" value="0"></td>
				<td>{{MC_4}}</td>
			</tr>{{/MC_4}}
		</tbody>
	</table>
</form>
<div class="hidden" id="MC_solutions">{{Answers}}</div>
<button id="BtnShuffle" onclick="onShuffle()">Shuffle</button>
<button id="BtnShowAnswer" onclick="onShowAnswer()">Show Answer</button>
<p id="output"></p>
{{#Sources}}<p class="small hidden" id="sources"><b>Sources:</b><br />{{Sources}}</p>{{/Sources}}
{{#Extra 1}}<p class="small hidden" id="extra1"><b>Extra 1:</b><br />{{Extra 1}}</p>{{/Extra 1}}
```
***
### MC type wtf (this type is not in the reference document, so for lack of a better name, it's stuck with this)
Fields:
* Title
* Question
* MC_1
* MC_2
* MC_3
* MC_4
* MC_5
* Answers
* Sources
* Extra 1

Back Template
```javascript
<script>
function shuffle(array) {
  var currentIndex = array.length, temporaryValue, randomIndex;

  // While there remain elements to shuffle...
  while (0 !== currentIndex) {

    // Pick a remaining element...
    randomIndex = Math.floor(Math.random() * currentIndex);
    currentIndex -= 1;

    // And swap it with the current element.
    temporaryValue = array[currentIndex];
    array[currentIndex] = array[randomIndex];
    array[randomIndex] = temporaryValue;
  }

  return array;
}

function onShuffle() {
	var solutions = document.getElementById("MC_solutions").innerHTML;
	solutions = solutions.split(" ");
	for (i = 0; i < solutions.length; i++) {
		solutions[i] = Number(solutions[i]);
	}
	
	var output = document.getElementById("output");
	
	var qrows = document.getElementById("qtable").getElementsByTagName("tr");
	
	var qanda = new Array();
	
	for (i = 0; i < qrows.length - 1; i++) {
		qanda[i] = new Object();
		qanda[i].question = qrows[i+1].getElementsByTagName("td")[1].innerHTML;
		qanda[i].answer = solutions[i];
	}
	
	qanda = shuffle(qanda);
	
	var mc_solutions = new String();
	
	for (i = 0; i < qrows.length - 1; i++) {
		qrows[i+1].getElementsByTagName("td")[1].innerHTML = qanda[i].question;
		solutions[i] = qanda[i].answer;
		mc_solutions += qanda[i].answer + " ";
	}
	mc_solutions = mc_solutions.substring(0, mc_solutions.lastIndexOf(" "));
	document.getElementById("MC_solutions").innerHTML = mc_solutions;
	
	document.getElementById("qtable").HTML = qrows;
}

function onShowAnswer() {
	var solutions = document.getElementById("MC_solutions").innerHTML;
	solutions = solutions.split(" ");
	for (i = 0; i < solutions.length; i++) {
		solutions[i] = Number(solutions[i]);
	}
	
	var output = document.getElementById("output");
	
	var atable = document.getElementById("qtable").cloneNode(true);
	atable.setAttribute("id", "atable");
	output.innerHTML = "richtige Antworten:<br />" + atable.outerHTML;
	
	var qrows = document.getElementById("qtable").getElementsByTagName("tr");
	var arows = document.getElementById("atable").getElementsByTagName("tr");
	
	for (i=0; i<solutions.length; i++) {
		arows[i+1].getElementsByTagName("td")[0].getElementsByTagName("input")[0].checked = solutions[i] ? true : false;
		if (solutions[i] && qrows[i+1].getElementsByTagName("td")[0].getElementsByTagName("input")[0].checked) {
			qrows[i+1].setAttribute("class", "correct");
		} else if (!solutions[i] && qrows[i+1].getElementsByTagName("td")[0].getElementsByTagName("input")[0].checked == false){
			qrows[i+1].setAttribute("class", "correct");
		} else {
			qrows[i+1].setAttribute("class", "wrong");
		}
	}
	document.getElementById("BtnShowAnswer").disabled = true;
	document.getElementById("BtnShuffle").disabled = true;
	
	document.getElementById("sources").classList.remove("hidden");
	document.getElementById("extra1").classList.remove("hidden");
}

document.addEventListener("DOMContentLoaded", function() {setTimeout(function() {onShuffle();}, 1)}, false);
</script>

{{#Title}}<h3 id="myH1">{{Title}}</h3>{{/Title}}
{{#Question}}<p>{{Question}}</p>{{/Question}}
<form>
	<table style="boder: 1px solid black" id="qtable">
		<tbody>
			<tr>
				<th></th><th>Answers</th>
			</tr>
			{{#MC_1}}<tr>
				<td style="text-align: center"><input name="MC_1" type="checkbox" value="1"></td>
				<td>{{MC_1}}</td>
			</tr>{{/MC_1}}
			{{#MC_2}}<tr>
				<td style="text-align: center"><input name="MC_2" type="checkbox" value="1"></td>
				<td>{{MC_2}}</td>
			</tr>{{/MC_2}}
			{{#MC_3}}<tr>
				<td style="text-align: center"><input name="MC_3" type="checkbox" value="1"></td>
				<td>{{MC_3}}</td>
			</tr>{{/MC_3}}
			{{#MC_4}}<tr>
				<td style="text-align: center"><input name="MC_4" type="checkbox" value="1"></td>
				<td>{{MC_4}}</td>
			</tr>{{/MC_4}}
			{{#MC_5}}<tr>
				<td style="text-align: center"><input name="MC_5" type="checkbox" value="1"></td>
				<td>{{MC_5}}</td>
			</tr>{{/MC_5}}
		</tbody>
	</table>
</form>
<div class="hidden" id="MC_solutions">{{Answers}}</div>
<button id="BtnShuffle" onclick="onShuffle()">Shuffle</button>
<button id="BtnShowAnswer" onclick="onShowAnswer()">Show Answer</button>
<p id="output"></p>
{{#Sources}}<p class="small hidden" id="sources"><b>Sources:</b><br />{{Sources}}</p>{{/Sources}}
{{#Extra 1}}<p class="small hidden" id="extra1"><b>Extra 1:</b><br />{{Extra 1}}</p>{{/Extra 1}}
```