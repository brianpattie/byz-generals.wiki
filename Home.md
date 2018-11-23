This is an implementation of Lamport's solution to the Byzantine Generals problem using oral messages.  It makes some simplifying assumptions:
1) No messages are lost.
2) The only possible commands are "ATTACK" and "RETREAT".
3) Traitorous generals relay orders correctly to odd numbered generals, and the opposite order to even numbered generals.


The code is executed like so:

    py byzgen.py <list of generals> <command> <m>

The list of generals is a string of characters, "L" for loyal generals and "T" for traitorous ones.  The first general will be the commander while the rest are lieutenants.
The command is a string, either "ATTACK" or "RETREAT" (case sensitive).
m is the level of recursion, a positive integer.  The solution is guaranteed to work so long as there are 3m + 1 or more generals, and at most m traitors.
 
Example input:
 
    py byzgen.py LTLLLTL ATTACK 2


Each general is represented by a thread.  Commander and lieutenants both use the same class General, but the commander
has an ID of 0, and lieutenant IDs are 1 and above.

A General thread is initialized with the following arguments:
1) int     id           This is simply a unique identifier for the general.
2) boolean loyal        Indicates if this general is loyal or not.
3) list    queues       This is an array of message queues.  Each general reads only from the queue whose
                        index matches their ID.   A general uses self.queues(self.id).get() to read their
                        incoming messages.
4) int     expected     An integer indicating how many messages a lieutenant expects to receive over the course of the simulation.

Messages objects contain three things:
1) string   order       A command,"ATTACK" or "REATREAT"
2) list     order_path  An arry of integers representing the chain of generals that this message was relayed through.
                        For example [0] means the message came straight from the commander.  [0, 1] means that this message was sent by lieutenant 1, and that it is a copy of the message lieutenant 1 received from the commander.
3) r_level  int         r_level is used to track how many times a message is to be relayed.

When a general receives a message with r_level = 0, they don't relay the message.  If r_level > 0, the general relays the message AFTER decrementing it and adding their id to the order_path.  Looking at an example, suppose the program is invoked with the command:

    py byzgen.py LLLLLTT ATTACK 2
    
The commander will send a message to every lieutenant that looks like so:

    order      = "ATTACK"
    order_list = [0]
    r_level    = 2
    
Lieutenant 1 will read that message and send the following message to every other lieutenant (all generals aside from those
that appear in the order_list, which is just the general and the lieutenant 1):

    order      = "ATTACK"
    order_list = [0, 1]
    r_level    = 1
    
Lieutenant 2 will relay the follwoing message to all remaining lieutenants:

    order      = "ATTACK"
    order_list = [0, 1, 2]
    r_level    = 0
    
None of the lieutenants that receive this message will relay it now that r_level is 0.

To decide what course of action to take, each lieutenant builds an order tree.  These trees are implemented using recursive python dictionaries for simplicity of programming.  If we execute "py byzgen.py LLLLT ATTACK 2" then lieutenant 1 (L1) would generate the tree we see below. _(PLEASE NOTE: "LLLLT ATTACK 2" is not actually guaranteed to work correctly because the m = 2 requires 7 generals, but these trees grow very fast, so this example is used only to demonstrate how the order tree is built)_

![Order Tree](https://imgur.com/a/Y47tgyu)
(Grey nodes represent messages received from traitorous generals)

Whenever a message is received, it's order is added in a node to the tree.  We iterate over the order_list to determine its position, using each integer as the dictionary key.  If L1 receives the following 3 messages:

    order      = "ATTACK"
    order_list = [0]
    r_level    = 2

    order      = "ATTACK"
    order_list = [0, 2]
    r_level    = 1

    order      = "ATTACK"
    order_list = [0, 2, 3]
    r_level    = 0

then the nodes in the image below will be inserted:

![Order Tree](https://imgur.com/a/LNIcW79)

Note that the order that L1 receives these messages does not influence the shape of the tree.  This is important because message order is not guaranteed.  If L1 received a message for position [0, 2, 3] before node [0, 2], then L1 would generate a node with order = None in position [0, 2] before inserting [0, 2, 3].

Once a general has received all of it's expected messages, it calls the majority() method of its order tree.  This calls the recursive majority() method of the root node.  The diagram below depicts the same kind of order tree as above, but instead of labeling them with the general that sent the message, we use the order stored in the node.  The majority() method is applied using a post-order traversal of the tree.  The majority() method replaces the order in each node with the most common order among the node and it's immediate children.  In the event of a tie, "RETREAT" is chosen as the default option.  Note that for leave nodes, the only order being considered is the leaf node's order.  Leaf nodes are never changed by the majority() method.  In the image below, majority() is being applied to the yellow node.  Orders included in the vote are those in the yellow and green nodes.

![Order Tree](https://imgur.com/a/w0W2suH)

Once majority() has been applied to every node, the root node will contain the order that will be chosen by every loyal general (assuming there are 3m + 1 or more generals, and at most m traitors).


Below are the results of a few test cases, including some failure cases when there are fewer than 3m + 1 generals with m traitors:

Test 1: Constraints satisfied

py byzgen.py LLLT ATTACK 1



Loyal General   0 took action ATTACK

Loyal General   2 took action ATTACK

Traitor General 3 took action ATTACK

Loyal General   1 took action ATTACK



Test 2: Constraints not satisfied

py byzgen.py TLLT ATTACK 1



Traitor General 0 took action ATTACK

Traitor General 3 took action ATTACK

Loyal General   1 took action ATTACK

Loyal General   2 took action RETREAT



Test 3: Constraints satisfied

py byzgen.py LLTLLTL ATTACK 2



Loyal General   0 took action ATTACK

Loyal General   3 took action ATTACK

Loyal General   4 took action ATTACK

Loyal General   1 took action ATTACK

Traitor General 5 took action ATTACK

Traitor General 2 took action ATTACK

Loyal General   6 took action ATTACK



Test 4: Constraints satisfied

py byzgen.py TLTLLTLLLL ATTACK 3



Traitor General 0 took action ATTACK

Loyal General   7 took action RETREAT

Traitor General 2 took action RETREAT

Loyal General   9 took action RETREAT

Loyal General   4 took action RETREAT

Loyal General   8 took action RETREAT

Loyal General   3 took action RETREAT

Traitor General 5 took action ATTACK

Loyal General   1 took action RETREAT

Loyal General   6 took action RETREAT



Test 5: Constraints satisfied

py byzgen.py TLLLTLLTTLLLL ATTACK 4



Traitor General 0 took action ATTACK

Loyal General   1 took action RETREAT

Loyal General   10 took action RETREAT

Loyal General   11 took action RETREAT

Loyal General   3 took action RETREAT

Loyal General   5 took action RETREAT

Loyal General   6 took action RETREAT

Traitor General 4 took action RETREAT

Loyal General   12 took action RETREAT

Loyal General   9 took action RETREAT

Traitor General 8 took action RETREAT

Loyal General   2 took action RETREAT

Traitor General 7 took action RETREAT



Test 6: Constraints not satisfied

py byzgen.py LLLLTLTTTLTLL ATTACK 4



Loyal General   0 took action ATTACK

Loyal General   12 took action ATTACK

Loyal General   11 took action RETREAT

Traitor General 10 took action ATTACK

Loyal General   2 took action ATTACK

Loyal General   3 took action RETREAT

Traitor General 7 took action ATTACK

Loyal General   1 took action RETREAT

Traitor General 8 took action ATTACK

Traitor General 4 took action ATTACK

Traitor General 6 took action ATTACK

Loyal General   5 took action RETREAT

Loyal General   9 took action RETREAT



Test 7: Constraints not satisfied

py byzgen.py TLLLLLLTLTTLLTLL ATTACK 5



Traitor General 0 took action ATTACK

Loyal General   11 took action RETREAT

Loyal General   15 took action RETREAT

Loyal General   3 took action RETREAT

Traitor General 7 took action RETREAT

Loyal General   6 took action RETREAT

Traitor General 10 took action RETREAT

Loyal General   14 took action RETREAT

Loyal General   2 took action RETREAT

Loyal General   1 took action RETREAT

Loyal General   4 took action RETREAT

Traitor General 9 took action RETREAT

Loyal General   5 took action RETREAT

Loyal General   8 took action RETREAT

Loyal General   12 took action RETREAT

Traitor General 13 took action RETREAT