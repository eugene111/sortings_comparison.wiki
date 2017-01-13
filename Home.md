## Tha app allows to compare performance of sorting algorithms.

![Comparison of algorithms](http://i12.pixs.ru/storage/5/9/5/200000comp_2287818_24755595.png)

To add new sorting algorithm necessary:

1. To implement the following interface (sort.sort_types.ISortType):

        ...
        public interface ISortType {
	         public int[] sort(int[] arr);
        }
        ...

2. To add a button into mvc.views.View.java like this:
          
        private JButton newBtn;
        ...
        newBtn= new JButton("New Algorithms");   
        c.gridx = 0;
        c.gridy = 9;
        frame.add(newBtn, c);
         ...
         public JButton getNewBtn(){
              return newBtn;
         }

3. To add into mvc.models.Model new entity like this:

	private NewAlgorithmType newAlgorithmType;

        ...
        public Model(){
    	   newAlgorithmType = new newAlgorithmType();
        }
        ...

	public SortingData sortAlgorithmType() {
		return sortViaX(newAlgorithmType);
	}

4. To add **ActionListener** into **mvc.controllers.Controller.java** like this:

        private ActionListener newBtnActionListener;
        ....
    	newBtnActionListener= new ActionListener() {

            public void actionPerformed(ActionEvent actionEvent) {  

            	SortingData sortData = model.sortViaNewAlgoritmSort();

		    view.setOutput(sortData.getStrArr());
		    view.setReportOutputField("Duration (ms): " + sortData.getPeriod());
            }
    	};                
    	view.getNewBtn().addActionListener(newBtnActionListener); 
