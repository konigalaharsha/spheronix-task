# spheronix-task
package arm;

public class studying {
    void study(){
        System.out.println("study for future");
    }
}
public class elementry extends studying{
    void upto5(){
        System.out.println("learn basics and lnguage");
    }
}
public class highschool extends studying{
    void upto10(){
        System.out.println("learn subjects deeply");
    }
}
public class inter extends studying{
    void upto12(){
        System.out.println("feature foundation");
    }
}
public class btech extends studying{
    void uptojob(){
        System.out.println("learn from to get a job");
    }
}
public class btech extends studying{
    void uptojob(){
        System.out.println("learn from to get a job");
    }
}
package arm;

public class main {
    public static void main(String[] args){
       elementry s1= new elementry();
       highschool s2=new highschool();
       inter s3=new inter();
       btech s4=new btech();
       s1.study();
       s1.upto5();
       s2.upto10();
       s3.upto12();
       s4.uptojob();
    }

}
