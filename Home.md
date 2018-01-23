Welcome to the Programming-Practice-Questions wiki!

Find all my codes to various data structure and algorithm questions. For now, I would post my solution to one of the questions from codingbat.com, an excellent, simple-to-use platform to practice java programming questions.
Given a non-empty array, return true if there is a place to split the array so that the sum of the numbers on one side is equal to the sum of the numbers on the other side.


canBalance([1, 1, 1, 2, 1]) → true
canBalance([2, 1, 1, 2, 1]) → false
canBalance([10, 10]) → true
Solution:
/*

1236 -> true 
1235 -> false  

*/
//i =2, j=3 , nums.length= 4
//sum1 = 6 sum2 = 6 
`public boolean canBalance(int[] nums) {
  
  int i = 0;
  int sum1 =0, sum2=0;
  int j = nums.length-1;
  sum1+=nums[i];
  sum2+=nums[j];
  
  while(i<j && i<nums.length && j>=0)
  {
    if((j == i+1) && (sum1==sum2))
    return true;
    if(sum1 == sum2)
    {
      i++;
      sum1+= nums[i];
      j--;
      sum2+= nums[j];
    }
    else if(sum1 < sum2)
    {
      i++;
      sum1+= nums[i];
    }
    else if(sum1 > sum2)
    {
      j--;
      sum2+= nums[j];

    }
     
  }
  return false;
  
}

`