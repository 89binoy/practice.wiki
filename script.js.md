const btn = document.querySelector('#btn');
const output=document.querySelector('#output');
// const input_types=document.querySelector('#input_type');
const input_type= addEventListener('select', input_types, true);
console.log(input_type);

function binary(b){

    b.preventDefault();

    const input = document.querySelector('#input').value;

    if (input === '' || input==isNaN || input<0){
        alert('Please enter a positive number');
        
    }

   

    let binaryNum=Number(input).toString(2);
   output.innerHTML=binaryNum;

}

btn.addEventListener('click',binary);