Env has 'input streams'  
input streams are data points that are changed by envs backend functions  
A nobjs neur can 'subscribe' to a particular input stream and will be feed that data point as input  
input streams can either be granular (single stream to single neur on single object) or very broad (single stream to many neurs on many objs).  
output streams are the same as input stream but reversed. A neur 'subscribes' to output stream, upon firing it will call a function pointer that interacts the env backend.  
any other details should be abstracted   

### Using the env api
1. Create initializing function for the environment
  * `void init_env_lr(struct env_control *ec, struct env_dat *dat, int env)`
  * The environment should keep a pointer to the env_control and env_dat structs as they are used to pass control information and data between the environment and backend engine
  * Create and array of doubles to hold values for istreams, the backend will grab these values. Note that depending on the rate of change of the values, the backend is not guaranteed to grab every value as it changes.   
  * 'Hook' your environment to the env api by calling `hook_env` - Send it the environment ID, pointer to the istream array, and the number of istream elements.

2. Create the main environment loop
  * create the function `void *main_loop(void *state)` - state is used to transfer state information back and forth between the api and the env, state of 0 is means to continue
  * output from the backend is submitted to a queue, the environment runs in its own thread and should grab work from the queue whenever it's ready. 
  * create pointer of type `struct job* work; `
  * Create the main while loop, make it continue when state == 0:   
    `int *main_state = (int *)state;`  
    `while((*maint_sate)==0) {`
  * In each loop grab the next job to be completed (output set by backend):  
    `work=get_next_output(env_id,env_api_control);//get next work`  
    get_next_output returns null if no work is in the queue or will return a pointer of type struct job