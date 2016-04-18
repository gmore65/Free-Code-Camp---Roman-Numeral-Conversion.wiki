Welcome to the Free-Code-Camp---Roman-Numeral-Conversion wiki!

**Javascript**
***


function convertToRoman(num) {
  //num = num.toString();
  var arrRom = [];
  var arrNum = num.toString().split("");
  var romeCD = 'CD'
  var romeXL = 'XL'
  var romeIV = 'IV'
  var romeI = 'I';
  var romeX = "X";
  var romeC = "C";
  var romeV = "V";
  var romeL = "L"
  var romeD = "D"
  var romeIX = "IX";
  var romeXC = "XC";
  var romeCM = "CM"
  var romeM = "M";
  var numLength = (arrNum.length);
  var arrEnd = numLength - 1;
  var arrMid = numLength - 2;
  var arrBig = numLength - 3;
	var v = numLength - 4;
console.log(arrNum.length)
  function rome(w, x, q, y, z) {
    var romefirst = [];
    

    if (z == 9) {
      romefirst.push(y);
    }

    if (z >= 5 && z < 9) {
      z = z - 5;
      romefirst.push(x);

    }
    if (z == 4) {
      romefirst.push(q);
    }

    if (z < 4) {
      for (var a = 0; a < z; a++) {
        romefirst.push(w);
        console.log(z);
      };

    }
    newrome = romefirst.join('');
    arrRom.unshift(newrome);

  }
  function mmm(i){
  //var row = arrNum.length -2;
        for(var e = 0; e <i ; e++){
        
          arrRom.unshift(romeM)};
  
  }
  for (var i = numLength; i > 0; i--) {
    var m = numLength - i;
    switch (m) {
      case 0:
        rome(romeI, romeV, romeIV, romeIX, arrNum[arrEnd]);
        break;
      case 1:
        rome(romeX, romeL, romeXL, romeXC, arrNum[arrMid]);
        break;
      case 2:
        rome(romeC, romeD, romeCD, romeCM, arrNum[arrBig]);
        break;

      default:
      console.log(v)
       mmm(arrNum[v]);
       v--;
        
        }
		
    }
    
    arrRom = arrRom.join('');
    console.log(arrRom);

  }



convertToRoman(18400);
