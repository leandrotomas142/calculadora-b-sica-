using System;
using System.Windows.Forms;

namespace CalculadoraWindowsForms
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnSumar_Click(object sender, EventArgs e)
        {
            double num1 = Convert.ToDouble(txtNumero1.Text);
            double num2 = Convert.ToDouble(txtNumero2.Text);
            double resultado = num1 + num2;

            lblResultado.Text = "Resultado: " + resultado;
        }

        private void btnRestar_Click(object sender, EventArgs e)
        {
            double num1 = Convert.ToDouble(txtNumero1.Text);
            double num2 = Convert.ToDouble(txtNumero2.Text);
            double resultado = num1 - num2;

            lblResultado.Text = "Resultado: " + resultado;
        }

        private void btnMultiplicar_Click(object sender, EventArgs e)
        {
            double num1 = Convert.ToDouble(txtNumero1.Text);
            double num2 = Convert.ToDouble(txtNumero2.Text);
            double resultado = num1 * num2;

            lblResultado.Text = "Resultado: " + resultado;
        }

        private void btnDividir_Click(object sender, EventArgs e)
        {
            double num1 = Convert.ToDouble(txtNumero1.Text);
            double num2 = Convert.ToDouble(txtNumero2.Text);

            if (num2 != 0)
            {
                double resultado = num1 / num2;
                lblResultado.Text = "Resultado: " + resultado;
            }
            else
            {
                MessageBox.Show("No se puede dividir entre cero.");
            }
        }
    }
}
