# Custom-Exception-Handling-Demo
A Java program using custom exception handling to validate transaction limits and throw an "Insufficient balance" error when a transfer falls below the minimum limit.
public class BankAccount extends Exception
{
   public String getMessage()
   {
       return "Insufficient balance";
   }
   public static void main(String args[])
   {
       float amount=50080;
       if(amount>=99 && amount<=50000)
       {
           System.out.println("Amount sent successfully");
       }
        
         else if(amount>50000)
           {
               System.out.println("limit exceeded ");
           }
           else {
               
           
           try {
               
            throw new BankAccount();
           }
           catch(BankAccount b)
           {
               System.out.println(b.getMessage());
           }
       }
   }
        
    }
    
