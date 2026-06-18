# Training---Instructor-Detail
This Program gives Detail of Instructor

class TrainingProgram{
        private String title;
        private String technology;
        private int roomNo;
        private Instructor instructor;
            
     TrainingProgram(String title,String technology,int roomNo,Instructor instructor){
                    
                     this.title=title;
                     this.technology=technology;
                     this.roomNo=roomNo;
                     this.instructor=instructor;
                
                     }

                 void display(){
                 System.out.println("Title Name:" + title);
                 System.out.println("Technology Name:" + technology);
                 System.out.println("Room No:" + roomNo);
                 System.out.println("Instructor:" + instructor);
              }

          void conduct(){
             System.out.println(instructor.getName()+"("+instructor.getId()+")"+" is teaching in " +title);
        }
  } 
   
  class Instructor{
          private String name;
          private int id;
   
          Instructor(String name,int id){
          this.name=name;
          this.id=id;
        }
       
        public String getName(){
            return name;
        }
        public void setName(String name){
            this.name=name;
        }
        public int getId(){
            return id;
        }

        public void setId(int id){
             this.id=id;
        }

  }

 class TrainingInstructorMain{
        public static void main(String args[]){
           
               
               Instructor T1 = new Instructor("Amol Sharma",25604);
               TrainingProgram javatraining = new TrainingProgram("Java Training","Industrial technology",406,T1);
              // javatraining.display();
               javatraining.conduct();
       }
 }    
  
