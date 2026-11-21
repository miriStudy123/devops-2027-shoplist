
1-ב־Compose, Compose עצמו בנה והריץ את ה־image ונתן לו שם אוטומטי (docker-backend) לפי שם התיקייה. Kubernetes לא בונה images, רק מריץ אותם לפי השם שכתוב ב־Deployment, ולכן בנינו בעצמנו עם -t ובחרנו שם קבוע וברור: shoplist-backend:local.
בלי imagePullPolicy: Never, Kubernetes היה מנסה להוריד את ה־image מהאינטרנט. ה־image קיים רק במחשב שלנו, ולכן ההורדה הייתה נכשלת וה־Pod לא היה עולה (ErrImagePull).

2--
הרצתי את הפקודה:
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("c2hvcHBhc3M="))
והתקבלה הסיסמה shoppass.

3--
הקובץ postgres-pvc.yml אחראי לכך. הוא יוצר דיסק קבוע (PVC) שקיים בנפרד מה־Pod, ו־postgres שומר בו את הנתונים דרך ה־volume שמחובר ל־/var/lib/postgresql/data. כשה־Pod נמחק, ה־PVC נשאר, וה־Pod החדש מתחבר אליו שוב.
הפקודה שכן הייתה מוחקת את המוצרים היא kubectl delete pvc postgres-pvc -n shoplist, כי היא מוחקת את הדיסק עצמו.

4--
ב־Kubernetes כל ה־Pods עולים במקביל, בלי סדר. אם backend עולה לפני ש־postgres מוכן, החיבור למסד נכשל, ו־backend מנסה שוב או קורס, ו־Kubernetes מפעיל אותו מחדש לבד, עד ש־postgres מוכן והחיבור מצליח.
מה שמונע מ־backend לקבל בקשות לפני שהוא מוכן הוא ה־readinessProbe (בדיקת httpGet ל־/health). כל עוד הבדיקה לא מצליחה, ה־Pod לא נכנס ל־endpoints של ה־Service, ולכן לא נשלחות אליו בקשות. גם ב־postgres יש readinessProbe (pg_isready), שדואג שלא יישלחו אליו חיבורים לפני שהוא מוכן.

5--
בדפדפן הנורית של backend הפכה לאדומה, ואחרי רענון רשימת המוצרים לא נטענה. ה־Pods של backend לא נפלו: הם נשארו 1/1 Running, כי שינינו רק את ה־Service ולא את ה־Pods.
get endpoints הראה <none> ל־backend, כי ה־selector של ה־Service חיפש Pods עם המדבקה app: backnd, ולא היה אף Pod כזה. ל־Pods יש את המדבקה app: backend. ה־Service לא מצא לאן להעביר בקשות, ולכן frontend לא הצליח להגיע ל־backend.

6--
שתני סביבה נקראים מה־ConfigMap רק פעם אחת, ברגע שה־Pod עולה. apply עדכן את ה־ConfigMap עצמו, אבל ה־Pod של backend שכבר רץ ממשיך עם הערך הישן שהעתיק כשעלה.
הפתרון הוא להפעיל מחדש את ה־Pods עם kubectl rollout restart deployment/backend -n shoplist. ה־Pods החדשים קוראים את ה־ConfigMap כשהם עולים ומקבלים את הערך החדש.

7--
בקבצים כתבנו shoplist כשם ה־namespace 12 פעמים: פעם אחת בכל קובץ (namespace: shoplist, וב־namespace.yml עצמו name: shoplist). עם app-config.yml שנוסף בד7, יש 13 הופעות ב־13 קבצים. שאר ההופעות של המילה הן שמות images, שם מסד הנתונים והערות, ואינן קשורות ל־namespace.
כדי להריץ עותק שני ב־shoplist-test נצטרך לשנות את כל הקבצים, כי בכל אחד מהם שם ה־namespace כתוב ידנית. זו בדיוק הבעיה ש־Helm פותר: מגדירים את השם פעם אחת במקום מרכזי, וכל הקבצים לוקחים אותו משם.