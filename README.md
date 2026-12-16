package inherit;
class Ticket
{
	int tid;
	int tprice;
	String source;
Ticket() //default constructor
{
	System.out.println("This is Ticket constructor");
}
Ticket(int tid,int tprice,String source )  //parameterised constructor
{
	System.out.println( tid+""+tprice+""+source );
}
	}



public class demo {

	public static void main(String[] args) {
		Ticket t1= new Ticket();
		Ticket t2=new Ticket(100,30,"railoneapp");
		Ticket t3=new Ticket(200,50,"UTS app");
		/*here you dont have to make a t1.tid then t1.tname direactly you ade a consstructor and just made an object and can within the 
		 * parameters it  helps to write fewer lines of code and it is reuseable
		 * */

	}

}
