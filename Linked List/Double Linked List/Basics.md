# Double Linked List

### Single Linked list is single directional but double linked list is bidirectional it moves forward and backwarrd
### Double linked list will point the next node also points the previous node so addition to single linked list structure we use a backward pointer also

## Represntation of doubly llinked list
```
class ListNode {
    public int data;
    public ListNode next;
    public ListNode prev;

    ListNode() {
        data = 0;
        next = null;
        prev = null;
    }

    ListNode(int x) {
        data = x;
        next = null;
        prev = null;
    }

    ListNode(int x, ListNode next, ListNode prev) {
        data = x;
        this.data = x;
        this.next = next;
        this.prev = prev;
    }
}
```
