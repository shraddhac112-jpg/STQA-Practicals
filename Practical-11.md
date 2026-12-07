
public class Calculator {

    public int add(int a, int b) {
        return a + b;
    }

    public int subtract(int a, int b) {
        return a - b;
    }

    public int multiply(int a, int b) {
        return a * b;
    }

    public int divide(int a, int b) {
        if (b == 0) {
            throw new ArithmeticException("Cannot divide by zero");
        }
        return a / b;
    }
}

##RESULT

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class CalculatorTest {

    Calculator cal = new Calculator();

    @Test
    void testAddition() {
        assertEquals(30, cal.add(10, 20));
    }

    @Test
    void testSubtraction() {
        assertEquals(10, cal.subtract(20, 10));
    }

    @Test
    void testMultiplication() {
        assertEquals(200, cal.multiply(10, 20));
    }

    @Test
    void testDivision() {
        assertEquals(2, cal.divide(20, 10));
    }

    @Test
    void testDivisionByZero() {
        assertThrows(ArithmeticException.class,
                     () -> cal.divide(10, 0));
    }
}
