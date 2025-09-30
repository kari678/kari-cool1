# kari-cool1
使用cool语言来创建队列
class Queue inherits Object {

    elements : List <- new List;  

    enqueue(x : Int) : SELF_TYPE {
        {
            elements.append(x);
            self;
        }
    };

    dequeue() : Int {
        if elements.isempty() then
            {
                out_string("Queue is empty, cannot dequeue.\n");
                0; 
            }
        else
            let first : Int <- elements.first() in
            {
                elements.remove_first();
                first;
            }
        fi
    };

    front() : Int {
        if elements.isempty() then
            {
                out_string("Queue is empty, no front element.\n");
                0;
            }
        else
            elements.first()
        fi
    };

    isempty() : Bool {
        elements.isempty()
    };

    print() : SELF_TYPE {
        {
            out_string("Queue: ");
            elements.print();
            out_string("\n");
            self;
        }
    };
};
class Main inherits IO {
    main() : Object {
        let q : Queue <- new Queue in {
            q.enqueue(10);
            q.enqueue(20);
            q.enqueue(30);
            q.print();                      
            out_string("Front: ");
            out_int(q.front());
            out_string("\n");                
            out_string("Dequeue: ");
            out_int(q.dequeue());
            out_string("\n");               
            q.print();                    
            while not (q.isempty()) loop
            {
                out_string("Dequeue: ");
                out_int(q.dequeue());
                out_string("\n");
               pool;
            }          
            out_int(q.dequeue()); 
            0;                       
        }
    };
};
在Linux上配置好环境后
coolc quance.cl 
spim quance.s
