You are given the head of a doubly linked list. You have to reverse the doubly linked list and return its head.

Examples:
```
Input:
   
Output: 5 <-> 4 <-> 3
Explanation: After reversing the given doubly linked list the new list will be 5 <-> 4 <-> 3.
   ```
```
Input: 
   
Output: 196 <-> 59 <-> 122 <-> 75
Explanation: After reversing the given doubly linked list the new list will be 196 <-> 59 <-> 122 <-> 75.
   ```
Constraints:
1 ≤ number of nodes ≤ 106
0 ≤ node->data ≤ 104


```cpp

/*
class Node {
  public:
    int data;
    Node *next;
    Node *prev;
    Node(int val) {
        data = val;
        next = NULL;
        prev = NULL;
    }
};

*/
class Solution {
  public:
    Node *reverse(Node *head) {
       Node* curr=head;
        Node* prev=NULL;
        if(curr==NULL || curr->next==NULL)
        return head;
        while(curr!=NULL)
        {
            prev=curr->prev;
            curr->prev=curr->next;
            curr->next=prev;
            curr=curr->prev;
        }
        return head=prev->prev;
        
    }
};
```
