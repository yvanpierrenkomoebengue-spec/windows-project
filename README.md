#  BY PIERRE YVAN NKOMO EBENGUE  : class Plastic_Window


#include <iostream>
#include <vector>
#include <iomanip>
#include <cstring>
#include <utility>
using namespace std;

class Window
{
private:
    int Glass_count;
    string Frame_material;
    int Fastening_elements_count;
    string Glass_package_manufacturer;
    string Frame_manufacturer;
    string Color;
    double Price;

public:

    Window()
    {
        Glass_count = 0;
        Frame_material = "";
        Fastening_elements_count = 0;
        Glass_package_manufacturer = "";
        Frame_manufacturer = "";
        Color = "";
        Price = 0;
    }

    Window(int g, string m, int f, string gm,
           string fm, string c, double p)
    {
        Glass_count = g;
        Frame_material = m;
        Fastening_elements_count = f;
        Glass_package_manufacturer = gm;
        Frame_manufacturer = fm;
        Color = c;
        Price = p;
    }

    ~Window()
    {
    }

    Window(const Window& w)
    {
        Glass_count = w.Glass_count;
        Frame_material = w.Frame_material;
        Fastening_elements_count = w.Fastening_elements_count;
        Glass_package_manufacturer = w.Glass_package_manufacturer;
        Frame_manufacturer = w.Frame_manufacturer;
        Color = w.Color;
        Price = w.Price;
    }

    Window& operator=(const Window& w)
    {
        if (this != &w)
        {
            Glass_count = w.Glass_count;
            Frame_material = w.Frame_material;
            Fastening_elements_count = w.Fastening_elements_count;
            Glass_package_manufacturer = w.Glass_package_manufacturer;
            Frame_manufacturer = w.Frame_manufacturer;
            Color = w.Color;
            Price = w.Price;
        }

        return *this;
    }

    int getGlassCount() const { return Glass_count; }
    string getFrameMaterial() const { return Frame_material; }
    int getFasteningCount() const { return Fastening_elements_count; }
    string getGlassManufacturer() const { return Glass_package_manufacturer; }
    string getFrameManufacturer() const { return Frame_manufacturer; }
    string getColor() const { return Color; }
    double getPrice() const { return Price; }

    void setGlassCount(int g) { Glass_count = g; }
    void setFrameMaterial(string m) { Frame_material = m; }
    void setFasteningCount(int f) { Fastening_elements_count = f; }
    void setGlassManufacturer(string gm) { Glass_package_manufacturer = gm; }
    void setFrameManufacturer(string fm) { Frame_manufacturer = fm; }
    void setColor(string c) { Color = c; }
    void setPrice(double p) { Price = p; }

    friend istream& operator>>(istream& in, Window& w)
    {
        cout << "Glass count: ";
        in >> w.Glass_count;

        cout << "Frame material: ";
        in >> w.Frame_material;

        cout << "Fastening elements: ";
        in >> w.Fastening_elements_count;

        cout << "Glass manufacturer: ";
        in >> w.Glass_package_manufacturer;

        cout << "Frame manufacturer: ";
        in >> w.Frame_manufacturer;

        cout << "Color: ";
        in >> w.Color;

        cout << "Price: ";
        in >> w.Price;

        return in;
    }

    friend ostream& operator<<(ostream& out, const Window& w)
    {
        out << setw(8) << w.Glass_count
            << setw(12) << w.Frame_material
            << setw(12) << w.Fastening_elements_count
            << setw(18) << w.Glass_package_manufacturer
            << setw(15) << w.Frame_manufacturer
            << setw(12) << w.Color
            << setw(10) << w.Price;

        return out;
    }
};

int main()
{
    vector<Window> windows(3);

    for (int i = 0; i < 3; i++)
    {
        cout << "\nWindow " << i + 1 << endl;
        cin >> windows[i];
    }

    double total = 0;

    cout << "\nWINDOW INFORMATION\n";

    cout << left
         << setw(8) << "Glass"
         << setw(12) << "Material"
         << setw(12) << "Fasteners"
         << setw(18) << "Glass maker"
         << setw(15) << "Frame maker"
         << setw(12) << "Color"
         << setw(10) << "Price" << endl;

    for (int i = 0; i < 3; i++)
    {
        cout << windows[i] << endl;
        total += windows[i].getPrice();
    }

    cout << "\nORDER PRICE: " << fixed
         << setprecision(2) << total << endl;

    return 0;
}
