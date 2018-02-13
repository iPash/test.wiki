<html>

<title>Kaiser Easy Status</title>

<h2 style=color:006666>Kaiser Easy Status v2</h2>

<script type="text/javascript">

function createStatus()
{

var a = document.getElementById('dmonth').value;
var b = document.getElementById('ddate').value;
var c = document.getElementById('dtime').value;
var d = document.getElementById('con').value;
var e = document.getElementById('grp').value;
var f = document.getElementById('commenttxt').value;


document.getElementById("hello").innerHTML="Your Status Comment";

document.getElementById("statuscomment").innerHTML= a + b + c "/" + d + "/"  + e + "/" + f;



}

</script>

<body style="font-family:Tahoma">


<pre>
<font face="Tahoma" size="2">
Next Follow-up Time in MNL TIME (MM-DD HH:MM):	<input type="text" id="dmonth" maxlength="2" size="1"/> - <input type="text" id="ddate" maxlength="2" size="1"/>  <input type="text" id="dtime" maxlength="5" size="3"/> <br />

Condition of Service/Device:			<select id="con">
		<option></option>
		<option value="UP">UP</option>
		<option value="DN">DN</option>
		<option value="DG">DG</option>
		</select>


Pending Action from:				<select id="grp">
			<option></option>
			<option value="VZ">VZ</option>
			<option value="PMO">PMO</option>
			<option value="CSC">CSC</option>
			<option value="DSP">Dispatch</option>
			<option value="UCC">UCC2L</option>
			<option value="DATA">DATA2L</option>
			<option value="TELCO">TELCO</option>
			<option value="CCSTAC">CCSTAC</option>
			<option value="CISCO">CISCO</option>
			</select>


Current Status or Next Action: 			<textarea id="ctxt" rows="2" cols="30"  maxlength="100"></textarea> 

<input type="button" value="Create" onclick=createStatus()>


<h2><p id="hello"></p></h2>
<p id="statuscomment"></p>
</pre>

</body>
</html>

