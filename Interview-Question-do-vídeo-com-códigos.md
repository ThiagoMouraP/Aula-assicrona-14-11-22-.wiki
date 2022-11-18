**Arrays Interview Question**:
Given an integer array that contains the elements 1 to 100.
How to find the missing element?

Assumption:
The array has only ONE missing element, and that missing element is an integer between 1 and 100 (inclusive).

Solution 2:
Calculate the sum of all the numbers, and compare it with the expected sum. The difference between the two is the missing element.


**Stacks & Queues Interview Question**
Why and when should you use Stack or Queue instead of Arrays  or List?

Solution:
they help to manage data in more a particular way than arrays and lists.
save time when debugging because you won’t have to wonder if someone randomly insert element into the middle of your list. 


Why are Stack or Queue useful in terms of time complexity? 
Adding or removing items in Stack and queue takes constant time, because you know exactly where they are located!

**Hash Table Interview Question**
Given an array of integers nums and an integer target, returns indices of the two numbers that they add up to target.
You may assume that each input would have exactly one solution, and you may not use same element twice.
You can return the answer in any order. 

Solution:
loop through each pair of items in the list
see if any of the sums of the pairs of items equals to the sum of the target.

Example 1:
Input: nums = [2, 7, 11, 15], target = 9
Output: [0,1]
Output: Because nums[0] + nums[1] == 9, we return [0, 1].

Example 2: 
Input: nums = [3, 2, 4], target = 6
Output: [1, 2]

Example 3:
Input: nums = [3, 3], target = 6
Output: [1, 2]

**Hash Table Interview Question (Space & Time Complexity)**
Time Complexity:
The efficiency of an algorithm
As the length of the input increases, how does it affect the efficiency of an algorithm?
Solution: O(N^2) - Quadratic. We iterate through all the elements in the input twice (N * N = N^2).

Space Complexity:
The space or memory required by the algorithm
As the length of the input increases, how does it affect the space of an algorithm?
Solution: O(1) - Constant. This algorithm doesn’t create any new data structures.

Hash Table Optimal Solution:

class Solution {
      public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> map = new HashMap<>();

        for (int i = 0; i < nums.length; i++) {
          map.put(nums[i], i);
        }

        for (int i = 0; i < nums.length, i++){
          int complement = target - nums[i];
          if (map.containsKey(complement) && map.get(complement) != i) {
            return new int[] {i, map.get(complement)};
          }
        }
      return null;
      }
    }


**Linked List Interview Question**
Delete all duplicate elements in a linked list

Assumption:
the list is sorted in ascending order.

Solution: 
public class Solution {
	public ListNode DeleteDuplicates (ListNode head) {
		ListNode list = head;
		
		while (list != null) {
			if (list.next == null) {
				break;
			}
			if (list.val == list.next.val) {
				list.next = list.next.next;
			} else {
				list = list.next;
			}
		}
		return head;
	}
}

**Trees Interview Question**

Given the root of a binary search tree, and a integer k, return the k^th smallest value (indexed) of all the values of the nodes in the tree.

Solution:
class Solution: 
	def kthSmallest(self, root: Optional [TreeNode], k: int) -> int:

		def inOrder(root):
			“”” Description
			:type root: ….
			:rtype: List
			>>> Example
			….
			“””
			if root == None:
				return []
			else:
				return inOrder(root.left) + [root.val] + inOrder(root.right)

		return inOrder(root)[k-1]

How would you do this as a human?
Start at the smallest element and count our way up
Relate to the computer science principles that we know?
We have a binary search tree 
We can use in-order traversal
Create a list, in-order traverse through the tree, and save the element list
Index into the k-1 element in the tree to find