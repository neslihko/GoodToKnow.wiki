
If you need to calculate the sum of the multiples of 3 or 5 can be calculated quite simple by looping from 1 to 999.

worst method 

public static void Solution(n) {
  var c = 0;
  for (var i=1; i < n; i++) {
    if (0 === i % 3 || 0 === i % 5)
      c+= i;
  }
  return c;
}

if you have a small number ,it does'n matter for compture but if you have  big range .
it has a  formula it is founded by Gauss summation .
we can use this formulation for multifles of 3 or 5.

public static void Solution(n) {

   var r = n / 3 | 0;
   var s = n / 5 | 0;
   var t = n / 15 | 0;

   return 3 * r * ++r + 5 * s * ++s - 15 * t * ++t >> 1;
}
solution(999);

