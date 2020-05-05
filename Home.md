Welcome to the Circuito-Semaforo-4-esquinas wiki!
int ROeste = 13;
int AOeste = 12;
int VOeste = 11;
int RSur = 10;
int ASur = 9;
int VSur = 8;
int REste = 4;
int AEste = 3;
int VEste = 2;
int RNorte = 7;
int ANorte = 6;
int VNorte = 5;
void setup()
{
  pinMode(ROeste, OUTPUT);
  pinMode(AOeste, OUTPUT);
  pinMode(VOeste, OUTPUT);
  pinMode(REste, OUTPUT);
  pinMode(AEste, OUTPUT);
  pinMode(VEste, OUTPUT);
  pinMode(RSur, OUTPUT);
  pinMode(ASur, OUTPUT);
  pinMode(VSur, OUTPUT);
  pinMode(RNorte, OUTPUT);
  pinMode(ANorte, OUTPUT);
  pinMode(VNorte, OUTPUT);
}

void loop()
{
  digitalWrite(VSur, HIGH); //Primer Verde
  digitalWrite(ROeste, HIGH);
  digitalWrite(REste, HIGH);
  digitalWrite(RNorte, HIGH);
  delay(8000);
  digitalWrite(VSur, LOW);
  delay(500);
  digitalWrite(VSur, HIGH);
  delay(500);
  digitalWrite(VSur, LOW);
  delay(500);
  digitalWrite(VSur, HIGH);
  delay(500);
  digitalWrite(VSur, LOW);// Se apaga Primer Verde
  digitalWrite(ASur, HIGH);
  digitalWrite(AEste, HIGH);
  delay(1500);
  digitalWrite(ASur, LOW);
  digitalWrite(AEste, LOW);
  digitalWrite(RSur, HIGH);
  //delay(8000);
  digitalWrite(REste, LOW);
  digitalWrite(VEste, HIGH);//Se ´prende segundo verde
  delay(8000);
  digitalWrite(VEste, LOW);
  delay(500);
  digitalWrite(VEste, HIGH);
  delay(500);
  digitalWrite(VEste, LOW);
  delay(500);
  digitalWrite(VEste, HIGH);
  delay(500);
  digitalWrite(VEste, LOW);//Se apaga el segundo Verde
  digitalWrite(AEste, HIGH);
  digitalWrite(ANorte, HIGH);
  delay(1500);
  digitalWrite(AEste, LOW);
  digitalWrite(ANorte, LOW);
  digitalWrite(REste, HIGH);
  digitalWrite(VNorte, HIGH);//Se prenede tercer Verde
  digitalWrite(RNorte, LOW);
  delay(8000);
  digitalWrite(VNorte, LOW);
  delay(500);
  digitalWrite(VNorte, HIGH);
  delay(500);
  digitalWrite(VNorte, LOW);
  delay(500);
  digitalWrite(VNorte, HIGH);
  delay(500);
  digitalWrite(VNorte, LOW);//Se apaga tercer Verde
  digitalWrite(RNorte, HIGH);
  digitalWrite(ANorte, HIGH);
  digitalWrite(AOeste, HIGH);
  delay(1500);
  digitalWrite(ANorte, LOW);
  digitalWrite(AOeste, LOW);
  digitalWrite(VOeste, HIGH);//Se prende Cuato Verde
  digitalWrite(ROeste, LOW);
  delay(8000);
  digitalWrite(VOeste, LOW);
  delay(500);
  digitalWrite(VOeste, HIGH);
  delay(500);
  digitalWrite(VOeste, LOW);
  delay(500);
  digitalWrite(VOeste, HIGH);
  delay(500);
  digitalWrite(VOeste, LOW);//Se apaga cuarto Verde
  digitalWrite(AOeste, HIGH);
  digitalWrite(ASur, HIGH);
  delay(1500);
  digitalWrite(AOeste, LOW);
  digitalWrite(ASur, LOW);
  digitalWrite(RSur, LOW);
  

  
  
  
  
  
  /*digitalWrite(ROeste, LOW);
  delay(500);
  digitalWrite(ROeste, HIGH);
  delay(500);
  digitalWrite(ROeste, LOW);
  delay(500);
  digitalWrite(ROeste, HIGH);
  delay(500);
  digitalWrite(ROeste, LOW);
  delay(500);
  digitalWrite(AOeste, HIGH);
  delay(1500);
  digitalWrite(AOeste, LOW);
  digitalWrite(VOeste, HIGH);
  delay(5000);
  digitalWrite(VOeste, LOW);
  delay(500);
  digitalWrite(VOeste, HIGH);
  delay(500);
  digitalWrite(VOeste, LOW);
  delay(500);
  digitalWrite(VOeste, HIGH);
  delay(500);
  digitalWrite(VOeste, LOW);
  delay(500);
  digitalWrite(AOeste, HIGH);
  delay(1500);
  digitalWrite(ROeste, HIGH); //Rojo en espera
  delay(31500);*/
  
  
}