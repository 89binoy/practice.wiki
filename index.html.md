<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>binary conversion</title>
  </head>
  <body>
    <h1>Decimal to binary conversion.</h1>

    <form action="">
      <label for="input_types">Select input type:</label>
      <select name="input_types" id="input_types">
        <option value="binary">Binary</option>
        <option value="decimal">Decimal</option>
        <option value="octal">Octal</option>
        <option value="hexa">Hexa-decimal</option>
      </select>

      <input type="number" id="input" placeholder="enter number..." />

      <button id="btn">Convert</button><br /><br /><br />

      <label for="output_types">Select output type:</label>
      <select name="output_types" id="output_types">
        <option value="binary">Binary</option>
        <option value="decimal">Decimal</option>
        <option value="octal">Octal</option>
        <option value="hexa">Hexa-decimal</option>
      </select>
      <label for="output"> number is: </label>
      <p id="output">""</p>
    </form>

    <script src="./script.js"></script>
  </body>
</html>
