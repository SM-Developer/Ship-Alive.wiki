```
class ship extend Object{
    //item
    enum ACTIVETYPE
    ACTIVETYPE type;
    int activeTime;

    // 기체
    string name;
    int maxHP;
    int HP;
    int speed;

    // bullet
    int shotSpeed;
    int shotNumber;
    int shotRange;

    // function
    void shoot() {
        for (shot Number) {
            // angle 조절
            bullet* = new bullet(angle, shotSpeed, shotRange)
        }
    }
}

class bullet extend Object{
    int shotSpeed;
    int shotRange;
}

class Player extend ship {

}

class Computer extend ship {

}

class Object {
    bool isAlive;
    double x, y;
    double angle;
}

class Part extend Object {
    enum PARTTYPE { SPEED, SHOTSPEED, SHOTNUMBER, SHOTRANGE };  
    PARTTYPE type;
}

class Box extend Object {
    enum ACTIVETYPE { 없음, 무적, 은신, 능력치상승, 강력한한방, 꽝 }
    ACTIVETYPE type;
}
```