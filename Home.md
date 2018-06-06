Welcome to the ExtractZip wiki!
public class ExtractZip 
    {
        ProgressBar progressBar1;
        TextBox lblStatus;
        string INSTALL_FOLDER = @"C:\Users\Admin\Desktop\plytki_paradyzPL.zip";
        string BURGOS_FOLDER = @"C:\Users\Admin\Desktop\tmp\";

        BackgroundWorker backgroundWorker1;
        public ExtractZip(ProgressBar progressBar, TextBox label)
        {
            progressBar1 = progressBar;
            lblStatus = label;
            backgroundWorker1 = new BackgroundWorker();

            // Create a background worker thread that ReportsProgress &
            // SupportsCancellation
            // Hook up the appropriate events.
            backgroundWorker1.DoWork += new DoWorkEventHandler(backgroundWorker1_DoWork);
            backgroundWorker1.ProgressChanged += new ProgressChangedEventHandler (backgroundWorker1_ProgressChanged);
            backgroundWorker1.RunWorkerCompleted += new RunWorkerCompletedEventHandler (backgroundWorker1_RunWorkerCompleted);
            backgroundWorker1.WorkerReportsProgress = true;
            backgroundWorker1.WorkerSupportsCancellation = true;

        }

        public void Extract(string surce, string dest)
        {
            INSTALL_FOLDER = surce;
            BURGOS_FOLDER = dest;

            backgroundWorker1.RunWorkerAsync();

            //return true;
        }

        /// <summary>
        /// Po zakończeniu wyświetla odpowiedni status
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void backgroundWorker1_RunWorkerCompleted(object sender, RunWorkerCompletedEventArgs e)
        {
            // The background process is complete. We need to inspect
            // our response to see if an error occurred, a cancel was
            // requested or if we completed successfully.
            
            if (e.Cancelled)
            {
                lblStatus.Text = "Task Cancelled.";
            }

            // Check to see if an error occurred in the background process.

            else if (e.Error != null)
            {
                lblStatus.Text = "Error while performing background operation.";
            }
            else
            {
                // Everything completed normally.
                lblStatus.Text = "Task Completed...";
            }

            //Change the status of the buttons on the UI accordingly
            //btnStart.Enabled = true;
            //btnCancel.Enabled = false;
        }

        /// <summary>
        /// Aktualizacja paska postępu GUI ProgressBar
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void backgroundWorker1_ProgressChanged(object sender, ProgressChangedEventArgs e)
        {
            // This function fires on the UI thread so it's safe to edit

            // the UI control directly, no funny business with Control.Invoke :)

            // Update the progressBar with the integer supplied to us from the

            // ReportProgress() function.  

            progressBar1.Value = e.ProgressPercentage;
            //Debug.WriteLine("Test: " + e.ProgressPercentage);
            lblStatus.Text = "Processing......" + progressBar1.Value.ToString() + "%";
        }

        /// <summary>
        /// Główna metoda wykonująza zadanie rozpakowywania 
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void backgroundWorker1_DoWork(object sender, DoWorkEventArgs e)
        {
            // The sender is the BackgroundWorker object we need it to
            // report progress and check for cancellation.
            //NOTE : Never play with the UI thread here...
            //for (int i = 0; i < 100; i++)
            {
                //Thread.Sleep(100);
                
                if (!Directory.Exists(BURGOS_FOLDER))
                {
                    Directory.CreateDirectory(BURGOS_FOLDER);

                }
                using (ZipFile zip = ZipFile.Read(INSTALL_FOLDER))
                {
                    // Delegacja do postępu progress Bar
                    zip.ExtractProgress += new EventHandler<ExtractProgressEventArgs>(CalculationProgress);

                    // Główna metoda rozpakowująca wskazany plik
                    zip.ExtractAll(BURGOS_FOLDER, ExtractExistingFileAction.OverwriteSilently);
                }

                // Periodically report progress to the main thread so that it can
                // update the UI.  In most cases you'll just need to send an
                // integer that will update a ProgressBar                    
                //backgroundWorker1.ReportProgress(20);

                // Periodically check if a cancellation request is pending.
                // If the user clicks cancel the line
                // m_AsyncWorker.CancelAsync(); if ran above.  This
                // sets the CancellationPending to true.
                // You must check this flag in here and react to it.
                // We react to it by setting e.Cancel to true and leaving
                if (backgroundWorker1.CancellationPending)
                {
                    // Set the e.Cancel flag so that the WorkerCompleted event
                    // knows that the process was cancelled.
                    e.Cancel = true;
                    backgroundWorker1.ReportProgress(0);
                    return;
                }
            }

            //Report 100% completion on operation completed
            backgroundWorker1.ReportProgress(100);
        }

        /// <summary>
        /// Oblicznie postępu i przekazanie tej informacji do RaportProgress
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void CalculationProgress(object sender, ExtractProgressEventArgs e)
        {
            if (e.TotalBytesToTransfer > 0)
            {

                backgroundWorker1.ReportProgress(Convert.ToInt32(100 * e.BytesTransferred / e.TotalBytesToTransfer));

            }
        }