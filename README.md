package redis;

import java.sql.*;
import redis.clients.jedis.Jedis;
import java.util.HashMap;
import java.util.Map;

public class MySQLToRedis {
    public static void main(String[] args) {
        // Conexión MySQL
    		String url = "jdbc:mysql://localhost:3306/employees";
        String user = "root";
        String password = "1234";

        try (Connection conn = DriverManager.getConnection(url, user, password);
             Statement stmt = conn.createStatement();
             Jedis jedis = new Jedis("localhost", 6379)) {

            System.out.println("✅ Conectado a MySQL y Redis");

            // Consulta empleados
            long inicio = System.currentTimeMillis();
            ResultSet rs = stmt.executeQuery("SELECT "
                    + "e.emp_no, "
                    + "e.first_name, "
                    + "e.last_name, "
                    + "e.gender, "
                    + "d.dept_name, "
                    + "s.salary "
                    + "FROM employees e "
                    + "JOIN salaries s ON e.emp_no = s.emp_no "
                    + "JOIN dept_emp de ON e.emp_no = de.emp_no "
                    + "JOIN departments d ON de.dept_no = d.dept_no "
                    + "WHERE s.salary > 800");

            while (rs.next()) {
            	String empNo = String.valueOf(rs.getInt("emp_no"));
            	String firstName = rs.getString("first_name");
            	String lastName = rs.getString("last_name");
            	String gender = rs.getString("gender");
            	String deptName = rs.getString("dept_name");
            	String salary = rs.getString("salary");

                // Guardar en Redis como Hash
                Map<String, String> employeeData = new HashMap<>();
                employeeData.put("emp_no", empNo);
                employeeData.put("first_name", firstName);
                employeeData.put("last_name", lastName);
                employeeData.put("gender", gender);
                employeeData.put("dept_name", deptName);
                employeeData.put("salary", salary);

                jedis.hset("employee:" + empNo, employeeData);

             // 🔹 Expiración: 3600 segundos (1 hora)
             jedis.expire("employee:" + empNo, 3600);

             System.out.println("➡️ Guardado en Redis con TTL: employee:" + empNo);
            }
            long fin = System.currentTimeMillis();
            System.out.println("Tiempo total: " + (fin - inicio) + " ms");

            System.out.println("✅ Migración completa");

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
