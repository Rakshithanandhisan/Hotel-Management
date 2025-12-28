# Hotel-Management

package com.HMS;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.Timestamp;
import java.util.Scanner;

public class Hotel_DAO {
	
	//INSERT THE DATA....
	
	public static void insert(Connection con ,Scanner sc) {
		try {
			System.out.println("Enter id : ");
			int id= sc.nextInt();
			sc.nextLine();
			System.out.println("Enter the Name");
			String name = sc.nextLine();
			System.out.println("Contact");
			long contact = sc.nextLong();
			System.out.println("Enter the Room");
			int room = sc.nextInt();
			String query ="INSERT INTO reservation(ID,NAME,CONTACT,ROOM_NO) VALUES (?,?,?,?)";
			PreparedStatement psmt = con.prepareStatement(query);
			psmt.setInt(1,id);
			psmt.setString(2, name);
			psmt.setLong(3, contact);
			psmt.setInt(4, room);
			int Count =psmt.executeUpdate();
			if(Count!=0) {
				System.out.println("Reservation Completed");
				System.out.println("Enjoy our Service....");	
			}
			else {
				System.out.println("Try again...");
			}
			con.close();
			psmt.close();
			sc.close();
		}
		catch(Exception e) {
			e.printStackTrace();
		}
	}
	
	// UPDATE THE DATA...
	
	
	public static void update(Connection con ,Scanner sc) {
		try {
			
			System.out.println("Enter the Name");
			String name = sc.nextLine();
			System.out.println("Contact");
			long contact = sc.nextLong();
			System.out.println("Enter the Room");
			int room_no = sc.nextInt();
			System.out.println("Enter id :--> to Update Reservation ");
			int id= sc.nextInt();
			String query ="UPDATE INTO RESERVATIONS SET NAME->,CONTACT->?,ROOM->? WHERE ID=?";
			PreparedStatement psmt = con.prepareStatement(query);
			psmt.setString(1, name);
			psmt.setLong(2, contact);
			psmt.setInt(3, room_no);
			psmt.setInt(4,id);
			int Count =psmt.executeUpdate();
			if(Count!=0) {
				System.out.println("Reservation Updated");
			}else {
				System.out.println("Try Again../ Invalid id../ Found History");
			}
			con.close();
		}
		catch (Exception e) {
			e.printStackTrace();
			
		}
	}
	
	//DELETE THE DATA
	
	public static void delete(Connection con ,Scanner sc) {
		try {
			
			System.out.println("Enter ID :");
			int id = sc.nextInt();
			String query ="DELETE INTO RESERVATIONS WHERE ID =?";
			PreparedStatement psmt = con.prepareStatement(query);
			psmt.setInt(1,id);
			int Count =psmt.executeUpdate();
			if(Count!=0) {
				System.out.println("Reservation Deleted");
			}else {
				System.out.println("Try Again..");
			}
			con.close();
		}
		catch (Exception e) {
			e.printStackTrace();
			
		}
	}
	
	//getbyId.
	
public static void getById(Connection con ,Scanner sc) {
		try {
			
			System.out.println("Enter ID :");
			int id = sc.nextInt();
			String query ="SELECT * RESERVATIONS WHERE ID =?";
			PreparedStatement psmt = con.prepareStatement(query);
			psmt.setInt(1,id);
			int Count =psmt.executeUpdate();
			if(Count!=0) {
				System.out.println("Reservation Shown");
			}else {
				System.out.println("Try Again..");
			}
			con.close();
		}
		catch (Exception e) {
			e.printStackTrace();
			
		}
}
	//VIEW ALL
	
public static void viewAll(Connection con ) {
			try {
				String query ="SELECT FROM RESERVATIONS ";
				PreparedStatement psmt = con.prepareStatement(query);
				ResultSet rs=psmt.executeQuery();
				System.out.println("All Reservations:");
				System.out.println("------------------");
				boolean found = false;
				while(rs.next()) {
					found=true;
					System.out.println("ID:"+rs.getInt("id"));
					System.out.println("Name :"+rs.getString("name"));
					System.out.println("Contact :"+rs.getDate("contact"));
					System.out.println("Room No:"+rs.getInt("room no"));
					System.out.println("-----------");
				}
				if(!found) {
					System.out.println("No Reservation available");
				}
				con.close();
			}
			catch (Exception e) {
				e.printStackTrace();
				
			}
	}

public static void getReservation(Connection con,Scanner sc) {
	try {
		System.out.println("Enter id: ");
		int id = sc.nextInt();
		String query ="SELECT FROM RESERVATION WHERE ID=?";
		PreparedStatement psmt = con.prepareStatement(query);
		psmt.setInt(1, id);
		ResultSet rs=psmt.executeQuery();
		System.out.println("ID \t Name \t Contact \t Room \t Date:");
		System.out.println("-------------------------------------------------------------------------");
		if(rs.next()) {
			int id1 = rs.getInt(1);
			String name = rs.getString(2);
			long contact = rs.getLong(3);
			int room = rs.getInt(4);
			Timestamp ts = rs.getTimestamp(5);
			System.out.println(id1+"\t"+ name+"\t"+ contact+"\t"+ room+ "\t" +ts);
			
		}else {
			System.out.println("Try Again!!!");
		}
		System.out.println("+--------------+-------------+--------------+---------------------");
	} catch(Exception e) {
		e.printStackTrace();
	}
	
}

}


______________________________MAIN METHOD______________________________
package com.HMS;

import java.sql.Connection;
import java.sql.DriverManager;
import java.util.Scanner;


//CONCLE BASED APPLICATION OR DATABASE APPLICATION
public class Main_Method {
	private static final String dburl = "jdbc:mysql://localhost:3306/hotel_db";
	private static final String user = "root";
	private static final String password ="Rakshitha@2902";
	public static void main(String[] args) {
		Connection con= null;
		Scanner sc=new Scanner(System.in);
		try {
			Class.forName("com.mysql.cj.jdbc.Driver");
			System.out.println("Loading Completed !!");
			con = DriverManager.getConnection(dburl,user,password);
			if(con!=null) {
				System.out.println("Connection Created");
			}
			else {
				System.out.println("Try Again");
			}
			System.out.println("Welcome to Hotel Reservation");
			System.out.println("Choose An Option...........");
			System.out.println("1. Check-In 2. Update Reservation 3. Check-Out 4. List of Reservation"+"5. Get Reservation  6. Exit");
			System.out.println("Enter Choice...");
			int choice = sc.nextInt();
			switch(choice) {
				case 1 : System.out.println("Welcome to Check-In : ");
						 Hotel_DAO.insert(con, sc);
						 break;
				case 2 : System.out.println("Welcome to Update Reservation : ");
				 		 Hotel_DAO.update(con, sc);
				         break;
				case 3 : System.out.println("Welcome to Check-Out : ");
		 		         Hotel_DAO.delete(con, sc);
		 		         break;
				case 4 : System.out.println("List of Reservation : ");
		 		 		 Hotel_DAO.getReservation(con, sc);
		 		 		 break;
				case 5 : System.out.println("Get Reservation : ");
		 		 		 Hotel_DAO.viewAll(con);
		                 break;
		 
					 
			
			}
		}
		catch(Exception e) {
			e.printStackTrace();
		}
		
	}

}
------------------------------------------------------------------------------------------

