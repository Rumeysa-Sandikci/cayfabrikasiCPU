public class cayfabrikasicpu {


	    public static void main(String[] args) {
	        int n = 4;
	        String[] surumler = {"Surum-1", "Surum-2", "Surum-3", "Surum-4"};
	        int[] cayKg = {120, 350, 80, 240}; 
	        int[] sure = {4, 3, 2, 5};        

	        
	        for (int i = 0; i < n; i++) {
	            for (int j = i + 1; j < n; j++) {
	                if (cayKg[j] > cayKg[i]) {
	                    int GeciciCay = cayKg[i];
	                    cayKg[i] = cayKg[j];
	                    cayKg[j] = GeciciCay;

	                    int GeciciSure = sure[i];
	                    sure[i] = sure[j];
	                    sure[j] = GeciciSure;

	                    String GeciciAd = surumler[i];
	                    surumler[i] = surumler[j];
	                    surumler[j] = GeciciAd;
	                }
	            }
	        }

	        int zaman = 0;
	        double toplamBekleme = 0;

	        System.out.println("Sira\tSurum\tCay(kg)\tSure\tBekleme\tBitis");
	        for (int i = 0; i < n; i++) {
	            int bekleme = zaman;
	            int bitis = zaman + sure[i];
	            toplamBekleme = toplamBekleme + bekleme;

	            System.out.println((i + 1) + "\t" + surumler[i] + "\t" + cayKg[i] + "\t" + sure[i] + "\t" + bekleme + "\t" + bitis);

	            zaman = bitis;
	        }

	        double ortalamaBekleme = toplamBekleme / n;
	        System.out.println("Ortalama Bekleme Suresi: " + ortalamaBekleme);
	    }
	}

