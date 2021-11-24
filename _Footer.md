using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Data;
using System.Data.SqlClient;

namespace WindowsFormsApp1
{
    public partial class Form1 : Form
    {
        private SqlConnection SqlConnection = null;

        private SqlCommandBuilder sqlBuilder = null;

        private SqlDataAdapter sqlDataAdapter = null;

        private DataSet dataset = null;
        public Form1()
        {
            InitializeComponent();
        }

        private void loadData() 
        {
            try 
            {
                sqlDataAdapter = new SqlDataAdapter("select *, 'delete' as [delete] from Users", SqlConnection);

                sqlBuilder = new SqlCommandBuilder(sqlDataAdapter);

                sqlBuilder.GetInsertCommand();
                sqlBuilder.GetUpdateCommand();
                sqlBuilder.GetDeleteCommand();

                dataset = new DataSet();

                sqlDataAdapter.Fill(dataset, "users");

                dataGridView1.DataSource = dataset.Tables["users"];

                for (int i= 0; i < dataGridView1.Rows.Count; i ++)
                    {
                    DataGridViewCell linkCell = new DataGridViewLinkCell();
                    dataGridView1[6, i] = linkCell;
                }


            }
            catch (Exception ex)
            {
                MessageBox.Show(ex.Message, "Ошибка",MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }
        private void Form1_Load(object sender, EventArgs e)
        {
           SqlConnection = new SqlConnection ("@")_;

            SqlConnection.Open();

            loadData();
        }
    }
}
