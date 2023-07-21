Welcome to the ElderNumber wiki!


We have a Created java in Elder number,and input to user


import java.util.Scanner;
class Duplicate
{
	public static void main(String[] args)
	{
		Scanner aw=new Scanner(System.in);
		int x,y,z;
		System.out.println("Enter the value of X :");
		x=aw.nextInt();
		System.out.println("Enter the value of y:");
		y=aw.nextInt();
		System.out.println("Enter the value of z");
		z=aw.nextInt();
		
		if(x>y && x>z)
		{
			System.out.println("x is greater than y and z:");
		}
		else if(y>x && y>z)
		{
			System.out.println("y is greater than x and z:");
		}
		else if(z>x && z>y)
		{
			System.out.println("z is greater than x and y:");
		}
		else
		{
			System.out.println("no less ");
		}
	}
}
