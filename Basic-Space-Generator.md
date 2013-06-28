####1. Determine size

    1. use defined `nodes`
    2. use defined `faces`
    3. roll a dice for `face` variance
    4. apply the variance
    5. use `nodes + faces - 1` for `paths`
####2. Determine contents

    1. use defined `star` over `nodes` ratio
    2. use defined `planet` over `nodes` ratio
    3. roll a dice for `star` variance
    4. roll a dice for `planet` variance
    5. apply the variances
    6. use `nodes - stars - planets` for `asteroids`
####3. Create Clusters

    1. create all stars
####4. Get Cosy Stars

    1. roll a dice for loneliness
    2. return stars that are not lonely
####5. Populate Cosy Stars

    1. for each `star`, create `planet`
        2. connect the `star` with that `planet`
    3. for all the remaining `planets`, create `planet`
        4. pick a random `star`
        5.  connect the `planet` with that `star`
####6. Get Extended Clusters
    
    1. for each `star`
        2. get all connections ( `planets` )
####7. Give Clusters an Asteroid

    1. for each `cluster`, create an `asteroid`
        2. pick a random `cluster object`
        3. connect the `asteroid` with that `cluster object`
####8. Assign Sparse Asteroids
    
    1. use defined `sparse asteroids` over `asteroids` ratio
    2. roll a dice for `sparse` variance
    3. apply the variance
    4. decrease `asteroids` by this number
####9. Interconnect Clusters with Asteroids

    1. define `outers` to be all the existing `asteroids`
    2. while there are `asteroids`
        3. for each `outer`, create another asteroid `new`
            4. connect the `outer` with `new`
            5. add `new` to the `cluster` of the `outer`
            6. set `new` to be the `outer`
            7. if there are `asteroids` left
                8. roll a dice, next if not satisfied 
                9. select random `cluster`
                10. select random `cluster object`
                11. connect the `outer` with `cluster object`
                12. merge the `clusters`
####10. Ensure Connected Clusters

    1. while there is more than one `cluster`
        2. select random `cluster`
        3. select random `other cluster`
        4. select random `cluster object` that is not a `star`
        5. select random `other cluster object` that is not a `star`
        6. connect the `other cluster object` with `cluster object`
        7. merge the `clusters`

####11. Connect Sparse Asteroids

    1. while there are `sparse asteroids`
        2. select random `object`
        3. create `asteroid` called `new`
        4. connect the `object` with `new`
        5. add `new` to the `cluster`
####12. Overconnect close nodes

    1. while there are `paths`
       2. select random `asteroid`
       3. traverse the `connections` up to defined `max`
       4. while a random `other asteroid` from `traversed` is already connected to `asteroid`
           5. next
       6. if nothing found, go back to `12.2`
       7. connect `asteroid` with `other asteroid`