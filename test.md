1 B
2 E
3 B
4 B
5 C
6 A
7 C
8 A
second stage
9 === - value bolon type iig tentsuu monu bish uu gej shalgadag, == zuvhun value tentsuu mon uu uguyu gedgiig shalgana
10
function addnumber(a, b) {
return a + b;
}

let c = addnumber(1, 2);

console.log(c);

11
callback function ni alivaa neg function iig duussanii daraa ajil ( ternii daraa ajillana shuu gej baigaa yum shig ajillana)

12

map() ni arrayd ajilldag funtion yum. ene ni array dotorh element bolgond ajilladag function.

13

loop - ugsun shaardlaga hurtel chini davtagdana
while - ehleh ymr negen zuil hurtel ajilna
14
filter() tuhain array aas minii ugsun condition nd daguulj nadad uguh jurmaar ajillana.
const nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

const oddNums = nums.filter(n => n % 2 !== 0);

console.log(oddNums);
third section

15
function countVowels(input) {
let count = 0;
const word = input.toLowerCase();
const vowels = "aeiou";

        for (let i = 0; i < word.length; i++) {
          if (vowels.includes(word[i])) {
            count++;
          }
        }

        return count;
      }

      console.log(countVowels("asoasosoasosaoao"));

16
function removeDuplicates(inputArray) {
let array = [];

for (let i = 0; i < inputArray.length; i++) {

    if (!array.includes(inputArray[i])) {
      array.push(inputArray[i]);
    }

}

return array;
}

const =toonuud = [1, 2, 2, 3, 4, 4, 5];
console.log(removeDuplicates(=toonuud));

17

function findMax(=toonuud) {

let max = =toonuud[0];

for (let i = 1; i < =toonuud.length; i++) {

    if (=toonuud[i] > max) {

      max = =toonuud[i];
    }

}

return max;
}

const myNumbers = [4, 7, 2, 8, 10, 3];
console.log(findMax(myNumbers));
18

function sumArray(toonuud) {

let total = 0;

for (let i = 0; i < toonuud.length; i++) {

    total = total + toonuud[i];

}

return total;
}

const myList = [1, 2, 3, 4, 5];
console.log(sumArray(myList));
19

20
