#include <iostream>
#include <cmath>

int main() {
    // Определение значений переменных
    double x = -2.235 * pow(10, -2);
    double y = 2.23;
    double z = 15.221;

    // Вычисление значения выражения S
    double S = pow(M_E, -y * abs(x - y)) * pow(abs(x - y), x + y) + 
               atanh(x) + atanh(z) + 
               pow(x, 6) + log(pow(y, 2));

    // Вывод результата
    std::cout << "Ответ: S = " << S << std::endl;

    return 0;
}
