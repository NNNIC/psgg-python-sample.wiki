Welcome to the psgg-python-sample wiki!


## Environment

- Windows 10 
- SYN-G-GEN
- Python

## How to make "m0" sample

### 1. Execute SYN-G-GEN and create a new state machine.

> (1) Select Python STARTER KIT. <br>
> (2) Set the state machine name to "TestControl".<br>
> (3) Set the document folder to "c:\hoge".<br>
> (4) Set the source folder to "c:\hoge".<br>
> (5) Create!<br>

### 2. Copy reference files and check if it works.<br>
> Copy psgg-c-sample/reference/Test.py to c:\hoge<br>
> Open Test.py using IDLE and run then the shell shows ""
> Double-click "make.bat" in c:\hoge then the batch shows "Hello!" as result of compiling and running.<br>
>> ![i0](https://github.com/NNNIC/psgg-c-sample/raw/master/wiki/i0.png)

3. Create a new state and connect.<br>
> Create a new state and input "printf("Hello again!!"); in 'init' cell.
>> ![i1](https://github.com/NNNIC/psgg-c-sample/raw/master/wiki/i1.png)
>> ![i2](https://github.com/NNNIC/psgg-c-sample/raw/master/wiki/i2.png)

4. Create a branch situation.
> (1) Create as below.
>> <img src="https://github.com/NNNIC/psgg-c-sample/raw/master/wiki/b1.png" width="100%" />
> (2) Open "implement source" and input code below.
>> 
<pre>
static void set_yes_or_no()
{
	srand((unsigned)time(NULL));
	int r = rand();
	printf("rand = %d\n",r );
	m_bYesNo = ((r % 2) == 0);
}
</pre>
> (3) make.bat
>> ![b2](https://github.com/NNNIC/psgg-c-sample/raw/master/wiki/b2.png)
