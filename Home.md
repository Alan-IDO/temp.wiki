leetcode 21  
let l3 = new ListNode();
    do
    {
        if(l1.val<=l2.val)
        {
            l3.val = l1.val;
            l1 = l1.next;
        }
    }
    while(l1.next!=undefined || l2.next!=undefined);
    console.log(l1,l2);
    return l3