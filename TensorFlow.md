* [Getting Started with TensorFlow](https://www.tensorflow.org/get_started/)
* []()

Basic neural net flow:

1. Load data
2. Data cleaning/munging/feature engineering
3. Test/train splits
    * Train data must be reformatted to n-by-1 numpy array to play nice with TensorFlow
        * `data.reshape(-1, 1)`
4. Standardize data
5. Build computational graph for the neural network
    * See "graph creation" below
6. Train the network using gradient descent (a.k.a. back propagation)
7. Evaluate performance and iterate

## Graph creation steps
1. **Clear graph:** `tf.reset_default_graph()` - resets graph state in memory (prevents duplication of graph features)
2. **Create data structures:** `<DATA> = tf.placeholder(dtype=<TYPE>, shape=(<SHAPE>), name='<NAME>'))` - creates placeholder data structure with given dtype for X and Y matrices
    * `None` for shape allows any arbitrary shape (i.e. allow arbitrary number of rows from dataset)
3. **Create layers:** `tf.layers.<TYPE>(<INPUT>, units=<NODES>, name=<NAME>, activation=<FUNC>)` - specify each network layer
4. **Create output layer:**
    * Regression output: `tf.layers.dense(<INPUT>, units=1, activation=None)` - regression output only requires a single unit and no activation function (returns sum of weighted inputs + bias).
5. **Choose loss function:** `tf.losses.<TYPE>(<TEST>, <PREDICT>)` - specify loss function for gradient descent/back-propagation
6. **Choose optimizer:** `tf.train.<TYPE>(<OPTIONS>)` - determines how model will learn through back-propogation
7. **Create training operation:** `<TRANING> = optimizer.minimize(<FUNC>)`

## Network training
1) **Initialize global variables:** `<INIT> = tf.global_variables_initializer`
2) **Create training run session:**

>      with tf.Session() as <NAME>:
>            <INIT>.run()
>     
>            for <VAR> in range(<ITER>):
>                <NAME>.run(<TRAINING>,
>                        feed_dict={<X_OBJ>:<X_TRAIN>, <Y_OBJ>:<Y_TRAIN>})

## Batching
1) **Split data into 'folds':** 

>     <NAME> = KFold(n_splits=<N>, shuffle=True, random_state=<NUM>)
>     batches = [x for x, _ in <NAME>.split(X_train, y_train)]
2) **Modify run loop:**

>     for batch in batches:
>         X_batch = X_train[batch]
>         y_batch = y_train[batch]
>         sess.run(training_op, feed_dict={X:X_batch, y:y_batch})

## Other Notes
* For multiple (not binary) classification, if encoded as a single variable (i.e. n = 1, 2, or 3) target must be converted to one-hot/dummy/binary format (i.e. `y = pd.get_dummies(y).values` -> .values call returns NumPy array)

## Saving/Restoring
* **Saving:** 
>     <NAME> = tf.train.Saver()    
>     <NAME>.save(<SESSION>, '<OUTPUT>.ckpt')
* **Restoring:**
>     <NAME> = tf.train.Saver() 
>     with tf.Session() as <NAME>:
>         <NAME>.restore(<SESSION>, '<OUTPUT>.ckpt')