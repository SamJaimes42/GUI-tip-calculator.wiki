import javax.swing.*;
import javax.swing. JOptionPane;
public class CalculateTipGUI {
    public static void main(String[] args) {
      
    {
 
   double tiprate = Double.parsedouble(JOptionPane.showInputDialog(null, "Insert tip rate: "));
          
   double subtotal = Double.parsedouble(JOptionPane.showInputDialog(null, "Insert subtotal: "));
   
     double tip = subtotal * tiprate;
     double total = subtotal +tip;
     
               
JOptionPane.showMeassageDialog(null, tip + "," + total);      
          
    

    
}
}
}
