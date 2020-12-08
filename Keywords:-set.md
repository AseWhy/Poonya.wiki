# set
The set operator is used to set a new value in the current context. For example, you have a variable x that exists in the previous context, but it gets in the way and you want to use the same variable x but so that the value in the previous context does not change. You can use set for this.

    set s = 'Some value';

    // Here we create's new context
    if(true){
        > s;

        set s = 'Some value#1';

        > s;
    }

The previous example would print `Some value` then` Some value # 1` then again `Some value`. This is because we first set the value of s to be `Some value`, then entered a new context, output s, and in this new context, set it to a new value` Some value # 1`. Moreover, since this is a new context, in the previous context the value of s remained the same, which we are convinced of by repeatedly displaying it below.

> And so, set is needed to create a variable in the current context.