### You can copy and paste this into an HTML file on your desktop and view it in the browser. ###

	<style>
		em {color: #888;}
	</style>

	<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.4/jquery.min.js"></script>


	<h3>Counting Letters</h3>
	<em>When you type, the letter count updates.</em>

	<p><input type="text" id="js-input-3" /></p>
	<p>
	  <em>Letter Count:</em>
	  <span id="js-output-4"></span>
	</p>
	<p>
	  <em>Vowel Count:</em>
	  <span id="js-output-5"></span>
	</p>

	<script src="http://boonyah.info/test/splint.min.js"></script>
	<script src="http://boonyah.info/test/jquery.splint.js"></script>
	<script>
	$(function () {
	  with(splint) {
	    var inCell = $("#js-input-3").cellOf("propertychange",
	                                         "keyup",
	                                         "input",
	                                         "paste");

	    var countCell = formula(count)(inCell);

	    var vowelCountCell = formula(function(s) {
	      return (s.match(/[aeiouy]/gi) || []).length
	    })(inCell);

	    $("#js-output-4").text(countCell);
	    $("#js-output-5").text(vowelCountCell);
	  }
	})
	</script>
