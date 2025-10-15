
     1.当形参与成员变量冲突
        class MyClass {
             public:
              int a; // 成员变量
              void setA(int a) { // 形参a
              this->a = a; // 使用this指针明确访问成员变量a
            } 
        };
    这里this->指向的就是成员变量，而不是所谓的形参，所以当出现形参与成员变量重名时，只需要用this来指明即代表成员变量。
    
     2.访问成员变量
        class Box {
        int length;  // 定义私有的整型成员变量length
    
        public:
            Box(int length) {  
            this->length = length;  // 构造函数，初始化成员变量length
        }
 
        int getLength() {
            return this->length;  // 访问成员变量length
        }
 
        void display() {
            std::cout << "Length: " << this->getLength() << std::endl;              // 类的成员函数，访问成员变量length和其他函数
        }
        };

        ①在构造函数Box中初始化length参数，由于类中length是私有的，那么我们初始化的时候，通过this指针指向类的length变量，将函数Box初始化后的 变量length赋值给成员变量。